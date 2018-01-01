## Capturing AIS/NMEA messages

I captured some messages using the [Quark-Elec QK-A021 AIS Receiver USB dongle][1] (with no antenna) by running the following commands on my Mac laptop while crossing the Solent on a Red Funnel car ferry which departed Southampton at ~1630 on Saturday, 23rd December 2017:

    # Identify the device name
    $ ls -l /dev | grep usb

    # Capture data on the USB "serial" port
    $ screen /dev/tty.usbmodem1411 38400

I then copied and pasted the messages into the following data file: [`2017-12-23-ais.nmea`][2]

## Decoding AIS/NMEA messages

I used the [`parse_nmea`][3] script to parse the NMEA messages using the following command:

     ./parse_nmea 2017-12-23-ais.nmea

This generated an output file: [`2017-12-23-ais.nmea.csv`][4]

I then imported this CSV file into [a Google Map][5]. Note that due to the absence of an antenna and/or no other ships being around in the Solent in the depths of winter, only the car ferry itself was recorded.
    
[1]: https://www.tindie.com/products/Quarkelec/a021-shipboatmarine-ais-receiver-usb-connector/
[2]: https://github.com/freerange/ais-on-sdr/blob/master/2017-12-23-ais.nmea
[3]: https://github.com/freerange/ais-on-sdr/blob/master/parse_nmea
[4]: https://github.com/freerange/ais-on-sdr/blob/master/2017-12-23-ais.nmea.csv
[5]: https://drive.google.com/open?id=1ivMpCWGHMwNvAj-dcojU5_1hofCc1wCx
