This _Quick Start Guide_ describes the hardware and software setup needed to run the _Example Design_.

In the demo configuration there is one possible software environment one hardware configurations:
1. _AXE5-Eagle runs a Linux Operating System_

To run a demo, follow the steps below:
1. Need to have a terminal emulator available capable of running at 115200 baud rate.
1. Download the .sof FPGA configuration from 
1. [prepare and install the SD Card](https://github.com/ArrowElectronics/Agilex-5/wiki/Prepare-and-Install-the-SD-Card).

## Configuration for Standalone Linux
The configuration for this example design is comprized of the following components:

* AXE5-Eagle (TEI0185-01) development board,
   * includes a 12VDC 40W power supply
   * includes Arrow-USB-Blaster (TEI-0004-02) for downloading to the FPGA
* Monitor with HDMI input
* HDMI cable
* Keyboard and Mouse with USB connectors

### Configure the MSEL DIP Switches
Select the SD card as the boot source for the HPS processor system

### Assemble the Hardware
* Insert the SD card in the J24 cage, on the right hand of the board.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/sdcard_j24.png" width="200" hspace="20"/><br>



***