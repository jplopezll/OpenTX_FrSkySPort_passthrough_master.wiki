# Electric circuit and oscilloscope connectios

In this page I will show what I could see when connecting a two channels USB oscilloscope to the FrSky S.Port pin and the RX and TX pins in the Pixhawk with the TTL-RS232 converter in the middle. Remember the circuit I used:

![R-XSR to Pixhawk converter](https://github.com/jplopezll/OpenTX_FrSkySPort_passthrough_0.0.1-dev/raw/master/images/FrSky_SPort_Pixhawk_wiring_v001.png)

In the following pictures, channel 1 (yellow) was always connected to the S.Port pin of the FrSky R-XSR receiver. It corresponds to pin 13 of the MAX232N. Channel 2 was connected to the Pixhawk serial4 pins. It will show voltage on pins 12 of the MAX232N (connected to serial4 RX pin of the Pixhawk) or 11 of the MAX232N (connected to serial4 TX pin of the Pixhawk).

> Please note that I never had the intention to do logic analysis of the transmission, I just wanted to know what were the electrical levels and make sure there was proper communication between the involved components.

# Before powering-up the Pixhawk

As you can see, the R-XSR is already polling to check if there are sensors connected to the bus.

You can see the polling frequency, 10 ms/div in the picture.

![Img01](https://github.com/jplopezll/OpenTX_FrSkySPort_passthrough_0.0.1-dev/raw/master/images/passthrough_prot_polling001.png)

Let me zoom in one of the requests, so that you can see in detail.

![Img02](https://github.com/jplopezll/OpenTX_FrSkySPort_passthrough_0.0.1-dev/raw/master/images/passthrough_prot_polling002.png)

Same on the next request on the same sequence. According to the specs, the polling for sensors discovery is sequential and sweeps all possible IDs before restarting.

![Img03](https://github.com/jplopezll/OpenTX_FrSkySPort_passthrough_0.0.1-dev/raw/master/images/passthrough_prot_polling003.png)

As you can see in the followin picture, time between polls is around 12 ms. According to specs, the cicle poll-response must be finished in <11 ms.

![Img04](https://github.com/jplopezll/OpenTX_FrSkySPort_passthrough_0.0.1-dev/raw/master/images/passthrough_prot_polling004.png)

# Powering-up the Pixhawk

Once the power-up cicle of the Pixhawk is completed, it will start answering to poll IDs. Remember I have connected the adapter to pins at serial4 and I have setup protocol 10 in the parameters list. For this I have used Mission Planner with the Pixhawk connected via USB to my computer.

![Img05](https://github.com/jplopezll/OpenTX_FrSkySPort_passthrough_0.0.1-dev/raw/master/images/passthrough_prot_poll_and_answer001.png)

According to protocol specs, once sensors are detected by the receiver, it will start spacing sequential poll requests to try to identify new sensors with the already identified IDs. You can see it does one each alternatively.

![Img06](https://github.com/jplopezll/OpenTX_FrSkySPort_passthrough_0.0.1-dev/raw/master/images/passthrough_prot_poll_and_answer002.png)

Now let's zoom in one of the anwsers to see how it does look like.

![Img07](https://github.com/jplopezll/OpenTX_FrSkySPort_passthrough_0.0.1-dev/raw/master/images/passthrough_prot_poll_and_answer003.png)

A bit more.

![Img08](https://github.com/jplopezll/OpenTX_FrSkySPort_passthrough_0.0.1-dev/raw/master/images/passthrough_prot_poll_and_answer004.png)

OK, here we are. You will see a square ripple on the top part. This is caused by the MAX232N internal timing. Even if it looks ugly, as the peak to valley voltage of the ripple is small, it is not a problem for the FrSky receiver. I was having perfect reception in my Taranis X9D+.

![Img09](https://github.com/jplopezll/OpenTX_FrSkySPort_passthrough_0.0.1-dev/raw/master/images/passthrough_prot_poll_and_answer005.png)

# Checking the Pixhawk side

Now it is time to see what is the Pixhawk doing. First we have a look at the TX pin (green line). Good, it is answering correctly and the MAX232N is inverting the logic so that we can feed it back to the S.Port pin.

![Img11](https://github.com/jplopezll/OpenTX_FrSkySPort_passthrough_0.0.1-dev/raw/master/images/passthrough_prot_pixhawkTXpin001.png)

Let's zoom in. We can se that the Pixhawk signal is perfect and that the ripple we saw before is due to the internals of the MAX23N. As mentioned before, it is not an issue, the ripple is effectively ignored by the FrSky receiver.

![Img12](https://github.com/jplopezll/OpenTX_FrSkySPort_passthrough_0.0.1-dev/raw/master/images/passthrough_prot_pixhawkTXpin002.png)

Now let's have a look to the RX pin (I have changed the green probe). We can see TX feedback into the RX pin. As the Pixhawk is in "TX mode" at this time, the feedback is ignored. Great!

![Img10](https://github.com/jplopezll/OpenTX_FrSkySPort_passthrough_0.0.1-dev/raw/master/images/passthrough_prot_pixhawkRXpin001.png)

And this is all. If you have questions, please let me know! I will do my best to try to answer them.
