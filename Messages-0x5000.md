# The code

Please note that I have extracted the parts relevant only to the message processing and that the script was designed modularly to allow implementing modifications without too much effort.

The challenge with this 0x5000 passthrough data is that messages get truncated in groups (chunks) of 4 bytes, then sent three times each group of 4, and severity is encoded in the last group of 4 bytes. There is no chunk id, no sequential id, nothing. You cannot even be sure that there was no message loss or that you will receive all the info.

As the documentation was not very clear on how the transmission was done, I firstly created a script to "sniff" raw data comming from the receiver. This script is in the code section if you need it. I saw that when the message was finished, zeroes were encoded as the byte to be transmitted. So the "end of message" character is a byte with seven zeores.

In my approach I just extracted the the four bytes of each chunk, checked if the chunk was the same or different than the previous one. If different, process; if same, ignore.

```lua
-- General parameters used across the script
local drawTime=0        -- Keep track of number of ticks for redraw or debugging
local queueTime=0       -- Keep track of queue process time used
local totalTime=0       -- Keep track of total run time used
local screenCleared=0   -- Track if lcd needs full wiping
local lastUpdtTelem=0     -- Last moment normal telemetry < 0x5000 was updated
local timeToTelemUpdt=1000  -- Minimum full layout redraw time (multiples of 10ms)
local drawPrio0=1       -- Inmediate redraw
local drawPrio1=4       -- Medium priority
local drawPrio2=8       -- Low priority
local drawPrio3=16       -- Minimum priority

-- Implementation of messages queue (up t0 10 will be recorded, scroll with + a - keys)
local msgsDisplay=0         -- Message to be displayed
local msgsRcvdPos=0         -- Index to position of the last messaged received
local msgsChunksMax=9       -- Maximum number of 4xchunks to be stored
local msgsChunksIndex=0     -- Index to current chunk beeing received
local msgsRcvd={}       -- FIFO bBuffer with the last 10 messages received from S.Port
  msgsRcvd[0]=""
  msgsRcvd[1]=""
  msgsRcvd[2]=""
  msgsRcvd[3]=""
  msgsRcvd[4]=""
  msgsRcvd[5]=""
  msgsRcvd[6]=""
  msgsRcvd[7]=""
  msgsRcvd[8]=""
  msgsRcvd[9]=""

local drawSection={}     -- Track what sections to redraw
  drawSection[0]=0
  drawSection[1]=0
  drawSection[2]=0
  drawSection[3]=0
  drawSection[4]=0
  drawSection[5]=0
  drawSection[6]=0
  drawSection[7]=0
  drawSection[8]=0

local function draw5000()
  -- Page footer area (passthrough messages)
  lcd.drawFilledRectangle(0,57,212,7,INVERS)
  lcd.drawFilledRectangle(0,57,212,7)
  lcd.drawText(0,57,((msgsRcvdPos+9-msgsDisplay)%10)..msgsRcvd[msgsDisplay],SMLSIZE)
  lcd.drawFilledRectangle(0,57,212,7,GREY(12))

  drawSection[0]=0
end

local function init_func()
  -- (I) Means decoding is already implemented

  -- 0x5000         -- (I) 32 bits. Sending 4 characters with 7 bits at a time. Msg sent 3 times.
  MsgSeverity=8     -- (I) 3 bits. Severity is sent as the MSB of each of the last three bytes of the last chunk (bits 24, 16, and 8) since a character is on 7 bits.
  MsgText=""        -- (I) 28 bits. The 7 LSB bits of each byte.
  MsgLastReceived="Nothing"
  MsgLastChunk=0
  MsgPrevChunk=""
  MsgByte1=0        -- (I) For the LSB of the message, bits 0 to 7
  MsgByte2=0        -- (I)    bits 8 to 15
  MsgByte3=0        -- (I)    bits 16 to 23
  MsgByte4=0        -- (I) For the MSB of the message, bits 24 to 31
end

---------------------------------------------------------------
-- Visible loop function
---------------------------------------------------------------
local function run(e)
  -- Record the time to print total exec time during debugging
  local runTime = getTime()
 
  -- Prepare to extract SPort data
  local sensorID,frameID,dataID,value = sportTelemetryPop()
  while dataID~=nil do
    -- unpack 0x5000  -- 32 bits. Sending 4 characters with 7 bits at a time. Msg sent 3 times.
    -- 0x5000         -- (I) 32 bits. Sending 4 characters with 7 bits at a time. Msg sent 3 times.
    --MsgSeverity=0     -- (I) 3 bits. Severity is sent as the MSB of each of the last three bytes of the last chunk (bits 24, 16, and 8) since a character is on 7 bits.
    --MsgText=" "       -- (I) 28 bits. The 7 LSB bits of each byte.
    --MsgLastReceived="No messages"
    --MsgLastChunk=0
    --MsgPrevChunk=""
    --MsgByte1=0        -- (I) For the LSB of the message, bits 0 to 7
    --MsgByte2=0        -- (I)    bits 8 to 15
    --MsgByte3=0        -- (I)    bits 16 to 23
    --MsgByte4=0        -- (I) For the MSB of the message, bits 24 to 31
    if dataID == 0x5000 then
      MsgByte1=bit32.extract(value,0,7)      -- For the LSB of the message, bits 0 to 7
      MsgByte2=bit32.extract(value,8,7)      --    bits 8 to 15
      MsgByte3=bit32.extract(value,16,7)     --    bits 16 to 23
      MsgByte4=bit32.extract(value,24,7)     -- For the MSB of the message, bits 24 to 31

      -- Decode the 32 bits chunk, 4 bytes
      local MsgNewChunk=""
      if (MsgByte4~=0) then
        MsgNewChunk=string.char(MsgByte4)
      else
        MsgLastChunk=1
      end
      if (MsgByte3~=0) then
        MsgNewChunk=MsgNewChunk..string.char(MsgByte3)
      else
        MsgLastChunk=1
      end
      if (MsgByte2~=0) then
        MsgNewChunk=MsgNewChunk..string.char(MsgByte2)
      else
        MsgLastChunk=1
      end
      if (MsgByte1~=0) then
        MsgNewChunk=MsgNewChunk..string.char(MsgByte1)
      else
        MsgLastChunk=1
      end

      -- If the new chunk is different from the last one and there is space, write
      if (MsgPrevChunk~=MsgNewChunk and msgsChunksIndex<msgsChunksMax) then
        MsgText=MsgText..MsgNewChunk
        MsgPrevChunk=MsgNewChunk
        msgsChunksIndex=msgsChunksIndex+1
      end

      -- If end of message detected, get severity, store in buffer and increment index
      if MsgLastChunk==1 then
        if MsgText~="" then
          MsgSeverity=(bit32.extract(value,23,1)*4)+(bit32.extract(value,15,1)*2)+bit32.extract(value,7,1)
          msgsRcvd[msgsRcvdPos]=SeverityMeaning[MsgSeverity]..MsgText
          msgsDisplay=msgsRcvdPos    -- This will set the display to the last received message (0)
          msgsRcvdPos=(msgsRcvdPos+1)%10
        end

        MsgLastChunk=0
        MsgText=""
        msgsChunksIndex=0
        -- Draw received data
        drawSection[0]=drawSection[0]+1
      end

    end

    if runTime > (lastUpdtTelem+timeToTelemUpdt) then
      -- Redraw all the screen from time to time
      screenCleared=0
    end

    -- Check if there are messages in the queue to avoid exit from the while-do loop
    sensorID,frameID,dataID,value = sportTelemetryPop()
  end

  -- Capture key press events
  if (e==EVT_PLUS_FIRST) then msgsDisplay=(msgsDisplay+1)%10 end
  if (e==EVT_MINUS_FIRST) then msgsDisplay=(msgsDisplay+9)%10 end


  -- If first called, wipe out the lcd
  if screenCleared==0 then
   lcd.clear()
   drawLayout()
   screenCleared=1
   --draw5000()        -- No need to draw this section with the layout
  end

  -- Adjust here the drawing priority
  if drawSection[0]>=drawPrio0 then draw5000() end

end

return{run=run, init=init_func}
```