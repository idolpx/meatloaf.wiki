## Making a Meatloaf — Lolin D32 Pro

To build a Meatloaf using a _Lolin D32 Pro_ board:

* Review the board-specific information below, then
* Follow the general [Build Meatloaf](Build-Meatloaf) instructions

## Ordering

The Lolin D32 Pro 2.0 board is available at AliExpress for 10-15 USD from https://www.aliexpress.us/item/2251832696801305.html (check Amazon first, it may be cheaper and would ship faster). This board is a WROVER (rather than WROOM) variant, with additional external RAM (PSRAM) to support the ESP32 chip. Bear this in mind if you use another type of ESP32 board as you may have application or performance issues without the extra RAM. If offered a choice, get a WROVER board with 16MB RAM; this will cater for future development and is not much more expensive than ones with less RAM.

![d32_pro_v2 0 0_1_16x16](assets/lolind32pro.jpg)

Here's how you wire it up.

<img width="660" alt="image" src="assets/lolind32pro.wiring.png">

The DIN connector shows the solder side. Most connectors have numbers on the pins. Look for those first. Use the wire from cat 5/6 cable and solder the ends to the DIN connector and to the Vias on the board. Dont forget the ground pin.

Here is another view of the connector - this is looking into the pins from the outside:

<img width="320" height="320" alt="image" src="https://github.com/user-attachments/assets/f9be2b11-3415-40c3-bf34-3a051d43a949" />
