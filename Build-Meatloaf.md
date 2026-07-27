## Making A Meatloaf

Building your Meatloaf device very simple. You only need:

* A supported microcontroller dev board, readily available from online sellers for 5-15 USD / EUR.
**The current recommended board uses an ESP32-S3-WROOM-1 module. It is a clone of the Freenove S3 and can be found for about  USD.**
  * At a minimum, you'll want integrated Wi-Fi support, and minimum 16MB FLASH and 8MB PSRAM.
  * An integrated SD Card reader is preferably
  * An onboard TFT display connector, or board-mounted TFT display, will add more functionality
  * Any ESP32-S3 dev board should work, though you'll have the easiest time with one of the boards
    that has been documented and tested
  * See
    [platformio.ini.sample](https://github.com/idolpx/meatloaf/blob/main/platformio.ini.sample)
    for the full list tested dev boards

* A male DIN-6 ([DIN 45322](https://en.wikipedia.org/wiki/DIN_connector)) connector

* 6 wires, or a short piece of cable with 6 or more conducters
  * A short length of CAT 5/6 network cable (no ends needed) works great

* USB power source (computer or wall adapter)
  * Many boards use USB-C connectors
  * Lower cost dev boards often use micro USB

* A FAT formatted SD Card (if using an SD Card reader)

* Optional: Meatloaf device case
  * There are many awesome 3D printed designs available

## Making connections

Most dev boards have plenty of general use GPIO pins available, which means there's no one way
that a given board must be wired up.

* If you're using one of the already documented boards, see the default
  board-specific [pin mappings](https://github.com/idolpx/meatloaf/tree/main/include/pinmap)
  that are known to work
  * The `PIN_IEC_*` lines define the GPIO pins that you must connect to the DIN connector
* If you're using a different board, or alternate configuration for a documented board, modify
  the project to support your board
  * Review all defined pins and update as needed
  * Use `GPIO_NUM_NC` for pin you haven't connected
  * Make sure `FLASH_SIZE` and `PSRAM_SIZE` are correct

These boards have (extra) board-specific instructions and pictures:
* [Lolin D32 Pro](Build-Meatloaf-‐-Lolin-D32-Pro)
* [Freenove ESP32-S3-WROOM-1](Build-Meatloaf-‐-Freenove-ESP32‐S3-WROOM‐1)


Most DIN connectors have numbers next to the pins. Look for those first.
Here's the Commodore IEC male connector pinout for reference. This is looking
at the pins from the solder side:

<table>
    <tr>
      <td>
<pre>PIN 1 SRQ
PIN 2 GND
PIN 3 ATN
PIN 4 CLK
PIN 5 DATA
PIN 6 RESET</pre>
      </td>
      <td>
        <img width="140" height="180" alt="iec male pinout" src="https://github.com/user-attachments/assets/c8610949-fcc9-4564-a7d6-32926e47385a" />
      </td>
      <td>
        <img width="147" height="180" alt="iec male plug" src="https://github.com/user-attachments/assets/81a8b409-1e42-40ad-931f-a7e3d8c6c9e1" />
      </td>
      <td>
        <img width="180" height="185" alt="iec pin numbers" src="https://github.com/user-attachments/assets/2db3fcd1-4210-4af4-ae62-7f7c93442e62" />
      </td>
    </tr>
</table>

Here is another view of the connector - this is looking into the pins from the outside:

<img width="320" height="320" alt="image" src="https://github.com/user-attachments/assets/f9be2b11-3415-40c3-bf34-3a051d43a949" />

**If you don't fancy doing any soldering, you can lash up a cable for your Meatloaf as follows - you'll need:**

*NB: This assumes your ESP32 board has male header pins fitted. If not, darn, you will have to do some soldering!*

* A Commodore serial interface cable (from your favourite supplier or auction site).
* 6 female dupont patch cables, or tear off a strip of 6 wires from a ribbon cable with female dupont connectors. About 5-10cm in length. (suppliers as above).
* A 6-way mains cable connector block (or 6 connectors cut from a strip of 10). (Your local hardware store or online).
* A multimeter or an electrical continuity testing (LED) screwdriver to test the wiring.
* Sidecutters or wire strippers or a sharp knife.

*Instructions*
* Cut your serial cable in half and remove about 10 cm of outside insulation to expose the inner wires. Keep the other half of the cable for future projects or modifications to your meatloaf.
* Use your sidecutters, strippers etc. to expose about 5mm of bare conductor on each wire.
* Use your multimeter or screwdriver to identify the correct wire for each plug connection shown in the above diagram and write down the numbers and colours. 
* Screw each wire in numeric sequence (according to the commodore connector) to one of the positions on your mains cable block.
* Cut the female connectors off one end of each of your dupont wires. You might want to leave the wire which will connect to the ESP32's ground connection a little longer than the others as it has further to go across the board.
* Strip about 10mm of insulation from each wire and fold the bare strands in half so that they double over and provide a bit more resistance to breaking.
* Screw these wires into your cable block - if you are lucky, you can sync colours with those from the serial cable. Use the serial cable numbering and colors you wrote down earlier to make sure you know how each dupont connector relates to the serial plug wiring.
* Double check all your work and make any necessary wiring corrections.
* Plug your dupont connectors onto your ESP32 board, referring to the wiring diagram above.
* You are now setup with a Meatloaf ready to be programmed (if not already done) and plugged into the serial port on your computer.

*If you have a soldering iron and some heat shrink sleeving, you can do away with the cable block and make a neater cable.*

Another variant is to prepare the half-Commodore cable as above and attach a 6-way female dupont connector to the bare wire end, to match the order that the wires need to connect to the ESP32. This looks neat, but does need a crimp tool and crimp connectors. Also, be aware that the pins used on the ESP32 board may change so the connector is no longer wired to match.

<img width="322" alt="Cable with dupont socket" src="assets/iec-pigtail.jpg">

## 3D Print A Case (optional)

To keep your Meatloaf device safe and cool, 3d print this case. 

https://www.thingiverse.com/thing:6405289

![PXL_20231229_004836659_small](assets/3dprintedcase.png)


## Adding the Special Sauce (Flashing Meatloaf)

Install your SD card and connect your device to the computer using a USB cable. The device should be recognized automatically.
* On Windows, the device will appear in the Device Manager under COM / SERIAL devices.
* On macOS, your device can be found by runnning `ls /dev/*usb*` from a terminal.

If it is not correctly identified, go to this page and install the device driver:

* The latest driver is available from https://www.wemos.cc/en/latest/ch340_driver.html.
* Backup copies in case the official page is down:
  * Windows: [CH341SER_WIN_3.5.1.ZIP](https://github.com/idolpx/meatloaf/files/13930373/CH341SER_WIN_3.5.1.ZIP)
  * macOS: [CH341SER_MAC_1.5.ZIP](https://github.com/idolpx/meatloaf/files/13930376/CH341SER_MAC_1.5.ZIP)

Head over to "https://flash.meatloaf.cc" using a browser that supports WebSerial. (Chrome, Brave, Edge, Opera).
Follow the instructions there to bake your Meatloaf and get it ready for use.

### Compiling and flashing Meatloaf from source code

A vital step is configuring the parameters in the `platform.ini` file. Follow the
[Build and Installation](https://github.com/idolpx/meatloaf/tree/main?tab=readme-ov-file#build-and-installation) instructions.

Open the device under the Platform IO plug-in and select Upload. It will then build and upload the firmware to the device. Depending on if you're on Windows or Linux, it will take some time. If all goes well, you'll see a success message and the firmware will be installed on the device.

Lastly, scroll down to the Platform section and select "Upload Filesystem Image".

![2024-01-14 00_09_04-PIO Home - meatloaf-specialty - Visual Studio Code](assets/pio3.png)

#### Changing device ID

By default, your Meatloaf enables all virtual drive devices. Device IDs 8-15 are dedicated to virtual drives.
This may conflict with other devices on the bus.  To fix this we need to disable the virtual drive IDs that are conflicting. We can use the "DISABLE" command.<br/>
All system commands are issued to the Meatloaf device (aka system device) at ID #30 on the command channel.

To disable ID #8 you would use the following command.
```
OPEN1,30,15,"DISABLE:8":CLOSE1
```

This setting is saved and when Meatloaf is reset it will remember that this device ID is disabled.
You can disable multiple device IDs at the same time by separating them with a comma.
```
OPEN1,30,15,"DISABLE:8,9,13,15":CLOSE1
```

To enable a device ID you just use the "ENABLE" command the same way.
```
OPEN1,30,15,"ENABLE:8":CLOSE1

or

OPEN1,30,15,"ENABLE:8,10,11":CLOSE1
```

# You're Done!
Now go check out ["Using Your Meatloaf"](https://github.com/idolpx/meatloaf/wiki/Using-Your-Meatloaf) to learn how consume your new Meatloaf.
