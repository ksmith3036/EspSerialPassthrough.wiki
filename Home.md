**Flashing ESP8266 (ESP-01) using Arduino**
===========================================

Hardware
--------

### Arduino

Arduino MKR series, Arduino Zero or compatibles, based on SAMD21 or SAMD51 MCU’s with at least 8 Kbytes of SRAM and 16 Kbyte of flash, working at 3.3 volt.

The MCU should have native USB for PC connection and hardware UART for connection to ESP, for best performance, like the SAMD-based MCU’s have.

![Arduino MKR ZERO (I2S bus & SD for sound, music & digital audio data)](Flashing%20av%20firmware_image001.jpg)

![](Flashing%20av%20firmware_image002.png)

*(ESP pinout diagram by blinkmaker on [www.instructables.com/Flash-or-Upgrade-Firmware-on-ESP8266-ESP-01-Module/](http://www.instructables.com/Flash-or-Upgrade-Firmware-on-ESP8266-ESP-01-Module/)*

 

### Hardware setup

Connect the ESP8266 (ESP-01) to the Arduino like this:

<table>
<col width="33%" />
<col width="33%" />
<col width="33%" />
<tbody>
<tr class="odd">
<td align="left"><p><strong>Arduino pin</strong></p></td>
<td align="left"><p><strong>ESP8266 (ESP-01) pin</strong></p></td>
<td align="left"><p><strong>Purpose</strong></p></td>
</tr>
<tr class="even">
<td align="left"><p>8 (D8)</p></td>
<td align="left"><p>CH_PD / EN (the marking differ)</p></td>
<td align="left"><p>Chip select / Chip enable signal. Used to enable and reset the ESP.</p></td>
</tr>
<tr class="odd">
<td align="left"><p>9 (D9)</p></td>
<td align="left"><p>GPIO0</p></td>
<td align="left"><p>Select flashing mode in ESP.</p></td>
</tr>
<tr class="even">
<td align="left"><p>10 (D10)</p></td>
<td align="left"><p>RESET</p></td>
<td align="left"><p>ESP reset.</p></td>
</tr>
<tr class="odd">
<td align="left"><p>RX (13 on MKR)</p></td>
<td align="left"><p>TX</p></td>
<td align="left"><p>Serial</p></td>
</tr>
<tr class="even">
<td align="left"><p>TX (14 on MKR)</p></td>
<td align="left"><p>RX</p></td>
<td align="left"><p>Serial</p></td>
</tr>
<tr class="odd">
<td align="left"><p>GND</p></td>
<td align="left"><p>GND</p></td>
<td align="left"><p>Ground</p></td>
</tr>
<tr class="even">
<td align="left"><p>VCC (3.3V / 3V3)</p></td>
<td align="left"><p>3V3</p></td>
<td align="left"><p>3.3V power</p></td>
</tr>
</tbody>
</table>

 

Firmware from Espressif
-----------------------

Firmware may be found at https://www.espressif.com/en/support/download/at.

Content of firmware download from espressif:

<pre><code>
 <b>Filename                                                                      Size</b>
 ESP8266_NonOS_AT_Bin_V1.7.4\.DS_Store                                          8196
 ESP8266_NonOS_AT_Bin_V1.7.4\ESP8266 NonOS AT Release Note.pdf                117598
 ESP8266_NonOS_AT_Bin_V1.7.4\bin\.DS_Store                                     10244
 ESP8266_NonOS_AT_Bin_V1.7.4\bin\blank.bin                                      4096
 ESP8266_NonOS_AT_Bin_V1.7.4\bin\boot_v1.7.bin                                  4080
 ESP8266_NonOS_AT_Bin_V1.7.4\bin\esp_init_data_default_v08.bin                   128
 ESP8266_NonOS_AT_Bin_V1.7.4\bin\at\.DS_Store                                   8196
 ESP8266_NonOS_AT_Bin_V1.7.4\bin\at\README.md                                   2182
 ESP8266_NonOS_AT_Bin_V1.7.4\bin\at\1024+1024\user1.2048.new.5.bin            413444
 ESP8266_NonOS_AT_Bin_V1.7.4\bin\at\1024+1024\user2.2048.new.5.bin            413444
 ESP8266_NonOS_AT_Bin_V1.7.4\bin\at\512+512\user1.1024.new.2.bin              413444
 ESP8266_NonOS_AT_Bin_V1.7.4\bin\at\512+512\user2.1024.new.2.bin              413444
 ESP8266_NonOS_AT_Bin_V1.7.4\bin\at_sdio\README.md                              1764
 ESP8266_NonOS_AT_Bin_V1.7.4\bin\at_sdio\1024+1024\user1.2048.new.5.bin       461732
 ESP8266_NonOS_AT_Bin_V1.7.4\bin\at_sdio\1024+1024\user2.2048.new.5.bin       461732
</code></pre>

![](Flashing%20av%20firmware_image003.png)

First part of ESP8266\_NonOS\_AT\_Bin\_V1.7.4\\bin\\at\\README.md:

<pre>
# Notice:
 AT firmware becomes larger since it supports more functions. So, we provide two firmwares here:
 * 1024+1024: Normal AT, which is compiled from ESP8266_NONOS_SDK/examples/at, and uses mbedTLS lib.
 * 512+512: Nano AT, which is compiled from ESP8266_NONOS_SDK/examples/at_nano, and uses SSL lib that supports less cipher suites.
 It is suggested to use normal AT(1024+1024), if your flash size is 2MB or larger.
 # BOOT MODE
 ## download
 ### Flash size 8Mbit: 512KB+512KB
     boot_v1.2+.bin              0x00000
     user1.1024.new.2.bin        0x01000
     esp_init_data_default.bin   0xfc000
     blank.bin                   0x7e000 & 0xfe000
 ### Flash size 16Mbit-C1: 1024KB+1024KB
     boot_v1.2+.bin              0x00000
     user1.2048.new.5.bin        0x01000
     esp_init_data_default.bin   0x1fc000
     blank.bin                   0xfe000 & 0x1fe000
</pre>

For an **ESP8266 with 8 Mbit / 1 Mbyte flash**, configure the ESP8266 Download Tool according to the information from the README.md file like below. Some deduction must be done, to find the correct files:

<table>
<col width="33%" />
<col />
<col />
<col />
<tbody>
<tr class="odd">
<td align="left"><strong>Text from README.md</strong></td>
<td align="left"><strong>Remark</strong></td>
<td align="left"><strong>Firmware file</strong></td>
<td align="left"><strong>Start address</strong></td>
<tr class="even"><td>
boot_v1.2+.bin                  0x00000
</td><td>
This means to choose a file with bootloader with version 1.2 or newer
</td><td>
bin\boot_v1.7.bin
</td><td>
0x0
</td></tr><tr class="odd"><td>
user1.1024.new.2.bin      0x01000
</td><td>
Finds this file in the 512+512 folder
</td><td>
bin\at\512+512\user1.1024.new.2.bin
</td><td>
0x1000
</td></tr><tr class="even"><td>
esp_init_data_default.bin  0xfc000
</td><td>
Matches with esp_init_data_default_v08.bin
</td><td>
bin\esp_init_data_default_v08.bin
</td><td>
0xfc000
</td></tr><tr class="odd"><td>
blank.bin           0x7e000 & 0xfe000
</td><td>
With two start addresses, this file must be flashed into two addresses
</td><td>
bin\blank.bin
</td><td>
0x7e000
</td></tr><tr class="even"><td>
&nbsp;
</td><td>
&nbsp;
</td><td>
bin\blank.bin
</td><td>
0xfe000
</td></tr>
</tbody>
</table>

For an **ESP8266 with 16 Mbit / 2 Mbyte flash**, configure the ESP8266 Download Tool according to the information from the README.md file like below. Some deduction must be done, to find the correct files:

<table>
<col width="33%" />
<col />
<col />
<col />
<tbody>
<tr class="odd">
<td align="left"><strong>Text from README.md</strong></td>
<td align="left"><strong>Remark</strong></td>
<td align="left"><strong>Firmware file</strong></td>
<td align="left"><strong>Start address</strong></td>
<tr class="even"><td>
boot_v1.2+.bin                  0x00000
</td><td>
This means to choose a file with bootloader with version 1.2 or newer
</td><td>
bin\boot_v1.7.bin
</td><td>
0x0
</td></tr><tr class="odd"><td>
user1.2048.new.5.bin      0x01000
</td><td>
Finds this file in the 512+512 folder
</td><td>
bin\at\1024+1024\user1.2048.new.5.bin
</td><td>
0x1000
</td></tr><tr class="even"><td>
esp_init_data_default.bin  0x1fc000
</td><td>
Matches with esp_init_data_default_v08.bin
</td><td>
bin\esp_init_data_default_v08.bin
</td><td>
0x1fc000
</td></tr><tr class="odd"><td>
blank.bin           0xfe000 & 0x1fe000
</td><td>
With two start addresses, this file must be flashed into two addresses
</td><td>
bin\blank.bin
</td><td>
0xfe000
</td></tr><tr class="even"><td>
&nbsp;
</td><td>
&nbsp;
</td><td>
bin\blank.bin
</td><td>
0x1fe000
</td></tr>
</tbody>
</table>
 

If having a flash of 16 Mbit or more or wanting to use the AT-SDIO version for 16 Mbit flash, refer to the ESP8266\_NonOS\_AT\_Bin\_V1.7.4\\bin\\at\_sdio\\README.md file.

### ESP firmware download tool

The ESP firmware flashing  tool may be downloaded from [https://www.espressif.com/en/support/download/other-tools](https://www.espressif.com/en/support/download/other-tools).

Unpack and run the flash download tool:

![](Flashing%20av%20firmware_image004.png)

A black window appears.

![](Flashing%20av%20firmware_image005.png)

Select Developer Mode

![](Flashing%20av%20firmware_image006.png)

Select ESP8266 DownloadTool

![](Flashing%20av%20firmware_image007.png)

Use SpiAutoSet to get parameters from ESP, by checking SpiAutoSet and pressing START with no files selected for flashing. Filenames may be listed, but they must be unchecked.

When using an Arduino MKR or Zero, baud rate could be set at up to 1500000 baud. If using an Arduino without native USB, 115200 should be used, and PASSTHROUGH_MODE should be set to FlashingMode in the sketch.

![](Flashing%20av%20firmware_image008.png)

The command window shows the working. Initially the flashing program connect using 115200 baud, sending a stub loader to the ESP. If another baud rate than 115200 is selected in the user interface, the baud rate is switched. Switching baud rates will only work for Arduinos with native USB connection to the PC, since they in fact ignore the baud rate between the PC and Arduino, always running at full USB speed, which for an SAMD21 is 12 Mbit/sec. The EspSerialPassthrough sketch detects the baud rate change command, and changes the baud rate between the Arduino and the ESP accordingly.

![](Flashing%20av%20firmware_image009.png)

The result for an ESP-01 / ESP8266 with 8 Mbit flash:

![](Flashing%20av%20firmware_image010.png)

The program finds the crystal frequency (CrystFreq) and flash size. In my case it keeps the SPI MODE set to QIO. Several tries flashing with SPI mode set to QIO failed, but an Internet search found that DOUT might be necessary to select manually.

**Uncheck SpiAutoSet** and select the appropriate SPI MODE, which for my ESP8266 was **DOUT**. SPI Mode seems to control the way the ESP flashes itself.

![](Flashing%20av%20firmware_image011.png)

Then select the correct files to flash, according to the README.md file of the ESP firmware, and click START:

 

![](Flashing%20av%20firmware_image012.png)

For baud rates, using an Arduino MKR with SAMD21 microcontroller, connected to the PC using native USB, I successfully have flashed with baud rates up to **1500000**.

Verify successful flashing
--------------------------

Reset the Arduino, which makes the Arduino program reset the ESP8266.

Open a serial monitor or terminal emulator like Putty. Make sure to send both NewLine and Carriage Return as line feeds. May manually be entered as Ctrl-M + Ctrl-J instead of using the ENTER key.

![](Flashing%20av%20firmware_image013.png)

Run the AT+GMR command:

![](Flashing%20av%20firmware_image014.png)

Firmware upgraded successfully!

 
