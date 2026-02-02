## Making a Meatloaf — Freenove ESP32-S3 WROOM Board

To build a Meatloaf using a
[Freenove ESP32-S3 WROOM](https://store.freenove.com/products/fnk0085?variant=44552293155014) board:

* Review the board-specific information below, then
* Follow the general [Build Meatloaf](Build-Meatloaf) instructions

## SD Card reader doesn't work?

Commonly available dev boards that look remarkably similar to official Freenove boards (but definitely
are not genuine Freenove boards) can be found at bargain prices, but often the SD Card reader does not
work due to pin 2 (`CS` - Chip Select) not being connected.

To fix the issue you can either:
* **Connect pin 2 to GND**.
  * As show in the **center example**, you can use the SD Card's shroud as ground.
  * Doing so means the SD Card will always be selected, and your board will not be able to
    communicate with other SPI devices you migth connect in the future.
* **Connect pin 2 to an unused GPIO pin**. For example, pin 41.
  * In the **left example** a bit of the plastic between two header pins has been removed in order to
    allow the wire to wrap around to the front of the board. This allows the installed header pins
    to still have full clearance. A piece of (Kaptop) tape has been applied to help prevent the
    wire from being knocked loose while handling the board.
  * In the **right example** no header pins were installed. The wire is connected directly from the
    back side of the board. While not shown in the example, adding a piece of (Kapton) tape
    would be a great way to protect the wire from being knocked loose while handling the board.

<img width="825" height="515" alt="sdcard cs fix x3" src="https://github.com/user-attachments/assets/31aa2d6a-0018-446f-825d-fa878b9e4552" />


