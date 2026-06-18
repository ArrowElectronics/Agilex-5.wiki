This _Quick Start Guide_ describes the hardware and software setup needed to run the _Example Design_.

In the demo configuration there is one possible software environment one hardware configurations:
1. _AXE5-GoldenEagle runs a Linux Operating System_

To run a demo, follow the steps below:
1. Need to have a terminal emulator available capable of running at 115200 baud rate.
1. Download the .sof FPGA configuration from _Need to add a link_
1. [prepare and install the SD Card](https://github.com/ArrowElectronics/Agilex-5/wiki/Prepare-and-Install-the-SD-Card).

## Configuration for Standalone Linux
The configuration for this example design is comprised of the following components:

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/linux-platform.png" width="800" hspace="20"/><br>

* AXE5-GoldenEagle (TEI0185-01) development board,
   * includes a 12VDC 40W power supply
   * includes Arrow-USB-Blaster (TEI-0004-02) for downloading to the FPGA
* Monitor with HDMI input
* HDMI cable
* micro-USB Cable
* Keyboard and Mouse with USB connectors
* Arrow-USB-Blaster download cable (adapter board)

### Configure the MSEL DIP Switches
Select the SD card as the boot source for the HPS processor system by setting MSEL2 and MSEL1 to __ONNN/OFFF__

   * _place holder for DIP switch image_

### Assemble the Hardware
* Insert the SD card in the J24 cage, on the right hand of the board.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/sdcard_j24.png" width="200" hspace="20"/><br>

* Attach the monitor to the AXE5-GoldenEagle using an HDMI cable
* Attach the keyboard and mouse to the AXE5-GoldenEagle using any of the 4 USB ports
* Attach the micro-USB cable to UART (J5) connector
 
 <img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/uart_j5.png" width="200" hspace="20"/><br>

* Connect the power supply to the AXE5-GoldenEagle J29 barrel connector
* Plug the AC-DC adapter into an AC outlet

### Run the demo

The AXE5-GoldenEagle board powers up when the 12VDC power is applied to it.

In addition to the SD card, the FPGA needs to be configured with its hardware configuration.

* Plug the Arrow-USB-Blaster (TEI0004-02) into J34 with the USB connector facing to the right.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/arrow-blaster.png" width="200" hspace="20"/><br>

* Open a Quartus Programmer window and download the .sof into the FPGA



***

**[Return - Table of Contents](https://github.com/ArrowElectronics/Agilex-5/wiki/Agilex-5-E-Series-AXE5-GoldenEagle-Development-Platform#table-of-contents)**  
**[Return - AXE5-GoldenEagle Platform](https://github.com/ArrowElectronics/Agilex-5/wiki/Agilex-5-E-Series-AXE5-GoldenEagle-Development-Platform)**  
