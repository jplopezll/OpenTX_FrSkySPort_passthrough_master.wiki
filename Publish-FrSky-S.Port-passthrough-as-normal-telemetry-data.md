# Standard telemetry screens

Yes, I know, you are familiar with the standard telemetry screen. You do not want fancy graphics, just your beloved big numbers on the screen. So, how to get the new only available passthrough data to your old screens?

Well, you just need to tell your script to take the passthrough data and publish it as standard telemetry. How? Let me show you...

# Scritp to relay data to the standard telemetry screen

First you need to take data from the S.Port Passthrough queue:

Then you must push data to the normal telemetry range. For this you must use the function `setTelemetryValue` as referenced in the [online documentation](https://opentx.gitbooks.io/opentx-2-2-lua-reference-guide/content/general/setTelemetryValue.html).

In the example bellow, I will be extracting GPSNumSats and GPSFix from message 0x5002 and publishing these two values in the telemetry screen.

```lua
-- Define used variables as local to all the script
local sensorID,frameID,dataID,value
local GPSNumSats
local GPSFix

-- Passthrough queue is obtained in the background in case the script is not
--  on the main screen
local function bgfunc()
  -- Prepare to extract SPort data
  sensorID,frameID,dataID,value = sportTelemetryPop()

  -- Loop until the passthrough FIFO buffer is empty
  while dataID~=nil do
    -- unpack 0x5002 packet
    if dataID == 0x5002 then
      GPSNumSats = bit32.extract(value,0,4)
      GPSFix = bit32.extract(value,4,2)
      --GPSHDOP = bit32.extract(value,7,7)*(10^(bit32.extract(value,6,1)-1))
      --GPSVDOP = bit32.extract(value,15,7)*(10^(bit32.extract(value,14,1)-1))
      --GPSAlt = bit32.extract(value,24,7)*(10^bit32.extract(value,22,2))  -- In dm
      --if (bit32.extract(value,31,1) == 1) then GPSAlt = -GPSAlt end
    end

    -- Check if there are messages in the queue to avoid exit from the while-do loop
    sensorID,frameID,dataID,value = sportTelemetryPop()
  end

  -- Push the data requested to the standard telemetry screen: IDs<0xFFFF
  -- Function definition: setTelemetryValue(id, subID, instance, value [, unit [, precision [, name]]])
  setTelemetryValue(5002,0,1,GPSNumSats,0,0,"GPSNumSats")
  setTelemetryValue(5002,0,2,GPSFix,0,0,"GPSFix")
end

local function run(e)
  -- Call the background function when the script is on the main screen
  bgfunc()
end

return{run=run background=bgfunc}
```

# Explanation of the primitive for telemetry data relay

Some remarks on the main function used here: `setTelemetryValue(id, subID, instance, value [, unit [, precision [, name]]])`.
* id: can be any number. Just be careful that it does not interefere with other potential telemetry ids already in use.
* subId: can be any number. Use it to group sensors in the discovery list.
* instance: can be any number. Use it to order sensors in the discovery list.
* value: this the figure that will be passed to the standard telemetry screen.
* unit: a value according to the list in the documentation ([see units list](https://opentx.gitbooks.io/opentx-2-2-lua-reference-guide/content/appendix/units.html)).
* precission: the number of decimals in case you are passing a non-integer number.
* name: the string that will be shown upon discovery of the sensor.


