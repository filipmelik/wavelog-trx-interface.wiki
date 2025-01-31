# How to build the hardware

## Supported ESP32 boards
This device was first developed using common plain "WROOM" ESP32 module. The device firmware is written in MicroPython, which is more demanding in terms of resources than if the firmware was written in C++. The reason for this decision is that MicroPython is much easier and faster to develop in, than in C++, at least for me :) The initial tests went OK even with the basic ESP32 module board, but I have hit the wall in terms of insufficient RAM memory size (the basic variant has about 100kB RAM). So I ordered another ESP32 development boards, with integrated SPIRAM (also known as PSRAM) with much bigger RAM size (megabytes) and newer, more feature-rich version of ESP32 microcontroller (S3). So I ordered and tested two different boards, which are working flawlessly and costs the same as the "basic" version (if ordered from AliExpress for example): 

- ESP32-S3 N16R8 (ESP32 with 16MB flash and 8MB RAM)
- ESP32-S3 N8R2 (ESP32 with 8MB flash and 2MB RAM)

Here is the image of boards I have tested so far:

![esp32 boards](https://github.com/filipmelik/wavelog-trx-interface/tree/main/misc/boards.jpeg)

## What do you need
- ESP32-S3 board with SPIRAM (preferably the ones that are tested)
- I2C OLED display 0,96 inch with SSD1306 driver chip

## Basic schematic
Building the device itself is pretty easy. It contains only display and few wires:

![device basic schematic](https://github.com/filipmelik/wavelog-trx-interface/tree/main/misc/esp32-schematic-basic.png)

The power to the board is supplied either using USB cable (5V), or when you have 5V power supply, you can connect it directly to the pin labelled `5Vin` on the board. Of course, you can power it from higher voltage in case you will add 5V voltage regulator in front of the board and the output of the regulator will be connected to the `5Vin` on the board. That is what I did on my prototype - I used plain old 7805 voltage regulator and its input is connected to my radio shack power supply. That means that each time I turn on my power supply, this device is powered on too.

Now, each radio can use different UART voltage levels, so you need to "insert" appropriate "level shifter" between the device and your radio.
This depends from radio to radio. Some might not need any voltage shifting at all, some are using RS232 voltage levels and some are using proprietary connection (like ICOM CI-V). Refer to the manual of your radio or search the web for clues. I do not know all the radios unfortunately :) 

### ICOM CI-V example wiring
Here is the example of wiring that I use with my Icom IC-7300 that use UART over 1 wire (ICOM is calling this CI-V):

![device schematic for icom ci-v](https://github.com/filipmelik/wavelog-trx-interface/tree/main/misc/esp32-icom-civ.png)




