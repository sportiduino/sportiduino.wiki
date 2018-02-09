### Схема и монтаж

The main components of the stations: microcontroller - Atmega328p-au, RFID module RC522, clock DS3231. Powered by 3 x AA batteries via the MCP1700T-33 linear regulator. Scheme and fee can be viewed in [Upvertet](https://upverter.com/AlexanderVolikov/a6d775cd45a22968/Sportiduino-MarkStantion/)

![Scheme](https://raw.githubusercontent.com/alexandervolikov/sportIDuino/master/Mark%20stantion/Scheme.jpg)

The components are mounted on a printed circuit board, with an RFID card, a soldered connection via a pin connector. You can order the manufacture of motherboards in China, for a batch of 30 cards it will cost around 1 $ per piece with delivery, gerber files are in the folder mark stantion.

![](https://raw.githubusercontent.com/alexandervolikov/sportIDuino/master/Mark%20stantion/PCB.PNG)

Interface implemented on the connector PBD-6, 6 contacts in two rows. As the box g1020BF. In the box a hole is drilled for the LED and the excess plastic is cut off so that the battery compartment gets into it.

[About the assembly and the initial setting of the station written here](https://github.com/alexandervolikov/sportiduino/wiki/Base-Stantion-assembly)

### Consumption

To reduce consumption while waiting for the competition, the Sleep mode is implemented for the controller as well as for the RC522, while consuming 0.02 mA (on the RFID card, the LED and pull-up resistor on the RST line must be removed / removed and the inductors replaced). During the operation of the sensor, up to 20 mA (up to 40 mA during the read-write) is consumed, one card polling cycle takes up to 20 ms.

By default, the station starts in standby mode. In this case, the cards are read once per second. Integral consumption up to 0.5 mA. Fully charged batteries last for 160 days. At the card tray (this is done by the installer or the first athlete), the station goes into the operating mode, by default, after 6 hours of inactivity, returns to the standby mode (the time can be changed using the byte settings see below).

In the operating mode, sleep occurs every 250 ms, thus, during operation, an integral consumption of about 1.7 mA can be expected. Fully charged batteries last for 45 days of continuous operation.

When the card master tray (UID is set in the firmware of the station), the station goes into sleep mode (entering sleep for 8 seconds), picks 3 times and reloads. In the sleep mode, the station integrally consumes 0.02 mA. Fully charged batteries last for 5 years. When a card is shipped, the station goes into standby mode, while the remaining battery charge is measured (3 signals - charge is less than 15%, 1 signal - charge is more than 15%), then a reboot

### Initial setting.

When using the firmware where watch-dog (avr / wdt.h) is used, it is necessary to re-boot the Bootloder on the microcontroller so that it works correctly. The firmware and instructions are here: https://github.com/Optiboot/optiboot

Also for work it is necessary to install the libraries DS3231 and RC522, in the latter some parameters are changed (the time to exit the sleep mode is reduced from 50 ms to 1 ms). Another thing to do is change the wire library in the folder where the Arduino IDE is installed (so that the station continues to work when the i2c line breaks down, and does not go into an endless loop). files located in the Arduino_Scetches /! library folder

After soldering all the components, You need to upload the Bootloader, I performed it with the help of another Arduino through a special firmware Arduino as isp, connected the SPI pins through the pins leading to the RFID module

### Firmware (Stantion)

After the feed enters the standby mode: the station wakes up every second and searches for a card. When a card is found, it goes into working mode with a card polling every 0.25 seconds.

At the card tray, the station reads the first card block, where the card number or the master card mark is stored, in the case of which it is being processed. If the card is normal, then the last recorded page is searched and the station number is read at the last mark. If the station number is the same, the station simply picks up. If the number is different, then the mark is written to the next block after the recorded one. If successful, the station sends a signal, and also records the fact of the mark in the internal EEPROM memory of the station (in the bit corresponding to the card number)

With a sleep card, the station picks three times, reboots and goes to sleep, with a sleep interval of 25 seconds. For the withdrawal from sleep, you need to bring any card. After that the station will go into standby mode. In this case, voltage measurement at the microcontroller will occur, if it is normal, 1 signal will occur, if it is below 3.1 (15% of the charge), then there will be three signals.

During operation, watch-dog is started, which restarts when the system hangs.

The time correction at the stations is carried out using a special card. To do this, it is applied to the gateway with the correct time and three seconds later to the mark station. It is also possible to adjust the station number, similarly with a card first applied to the gateway, in which the new number is entered via the Serial port, and then applying a mark to the station, is written to the EEPROM memory of the station. To remove the data recorded on the EEPROM memory of the marked card numbers, it is transmitted using a dump-card

![](https://raw.githubusercontent.com/alexandervolikov/sportiduino/master/Images/Stantion-blockscheme.png)

Byte settings. It is programmed using the master-card settings. Responsible for the duration of the operating mode according to the table below and for the operation mode of the stations - with or without separate start and finish stations. In the switched-on mode, the start station (number = 240) will only accept cleaned cards, other stations will react to the card only with a mark at the start-up station, and after the finishing station (number = 245) the card will no longer be marked at other stations before cleaning. This will avoid annoying mistakes and accidents. In the future, perhaps, the functional will develop.

![](https://raw.githubusercontent.com/alexandervolikov/sportiduino/master/Images/Setting-byte.PNG)

### Password system.
Because the system is open and all the specifications are available to everyone, someone can write with any NFC device any master chip. There is the possibility of vandalism - reprogramming of established stations. And then, unlike if the station was simply broken down, the error might turn into results, which is difficult to notice and which can affect the places. To protect against this phenomenon, a password system was introduced.

The password consists of three numbers from 0 to 255 (three bytes). The default password is 0,0,0. A master configuration chip is used to send the password to the mark station. When you apply this chip to the station marks, if the old password is the same, then a new password is recorded. All master-chips work only with the correct password in the first line. Also a byte of the settings is copied. The station picks twice and reboots. When the sleep chip is presented (with the correct password), the station will reset the password and settings, leading the bytes to 0.0.0.0. Enters sleep mode and reboots. Information about passwords and station setup is stored in the EEPROM memory.

It should be borne in mind that by default, when manufacturing stations, all bytes are 0, so master chips are accepted only with a password of 0,0,0.

### Testing stations

For testing, a special firmware is implemented, which makes it relatively fast. When you load it, you can turn on the Serial monitor. At first, the watch will be checked for operability. They will load the time - 100000000, in a second it will be requested and the value should increase by one. Then there will be a light-sound signal.

Then you can test the work of the reader, for this you need to send a digit to the port, then bring the chip, after reading it you need to remove it.
The testing itself is as follows. The station is disconnected from the serial-port, batteries are inserted into it. After the signal, you need to put the chip on the station in the reading area. The station will give out one signal - the EEPROM station will start testing if some byte of the broken station gives out three short signals (see what specific it will be possible later through the serial-port). If all is well, after 10 seconds the station will give out two signals and go into the testing cycle. The cycle consists in recording and verifying the recording of the chip. Two kinds of errors are detected - a connection error, when the station does not see the chip and a write error if an error occurred during recording. Each 1000th cycle (approximately every 20 minutes) records data in the internal memory - time, number of errors, and the measured voltage on the batteries.
During testing, it is good to put the station together with the chip in the freezer, which is tested for cold resistance. Similarly, you can put in the sun or battery.
After the test, you need to include the serial port and send the number 2 to the port. The test results will appear.