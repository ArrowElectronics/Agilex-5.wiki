# Table of Contents
[Quick Start Guide](#quick-start-guide)\
[Build Instructions](#build-instructions)

## Quick Start Guide

This _Quick Start Guide_ describes the hardware and software setup needed to run the _Yocto Linux Command-Line demo_.


In this demo configuration, hardware configurations runs a Yocto Linux which uses a terminal emulator to communicate with the user.

To run a demo, follow the steps below:
1. [Build the Golden System Reference Design (GSRD)](https://github.com/ArrowElectronics/Agilex-5/wiki/Golden-System-Reference-Design-(GSRD))
1. Need to have a terminal emulator available capable of running at 115200 baud rate.
1. Download the .sof FPGA configuration from _Need to add a link_
1. [prepare and install the SD Card](https://github.com/ArrowElectronics/Agilex-5/wiki/Prepare-and-Install-the-SD-Card).

## Configuration for Standalone Linux
The configuration for this example design is comprised of the following components:

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/yocto-linux.png" width="800" hspace="20"/><br>

* AXE5-Eagle (TEI0185-01) development board,
   * includes a 12VDC 40W power supply
   * includes Arrow-USB-Blaster (TEI-0004-02) for downloading to the FPGA
* micro-USB Cable
* Arrow-USB-Blaster download cable (adapter board)

### Configure the MSEL DIP Switches

The MSEL2 and MSEL1 DIP switched need to be set to either ON:ON or ON:OFF. OFF:OFF is for JTAG ONLY configuration.

   * _place holder for DIP switch image_

### Assemble the Hardware
* Insert the SD card in the J24 cage, on the right hand of the board.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/sdcard_j24.png" width="200" hspace="20"/><br>

* Attach the micro-USB cable to UART (J5) connector
 
 <img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/uart_j5.png" width="200" hspace="20"/><br>

* Connect the power supply to the AXE5-Eagle J29 barrel connector
* Plug the AC-DC adapter into an AC outlet

### Run the demo

The AXE5-Eagle board powers up when the 12VDC power is applied to it.

In addition to the SD card, the FPGA needs to be configured with its hardware configuration.

* Plug the Arrow-USB-Blaster (TEI0004-02) into J34 with the USB connector facing to the right.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/arrow-blaster.png" width="200" hspace="20"/><br>

* Open a Quartus Programmer window and download the .sof into the FPGA

## Build Instructions

This build flow is derived from the instructions on the [Building Bootloader for Agilex 5 page on RocketBoards](https://www.rocketboards.org/foswiki/Documentation/BuildingBootloaderForAgilex5) 

### Prerequisites

* Host machine running Linux (for Quartus, ATF, U-Boot, Linux & Yocto). Ubuntu 22.04 was used, but other versions may work too. For Quartus only, optionally, a Host Machine running Windows.
* Internet connection to download the tools and clone the repositories from github. If you are behind a firewall you will need your system administrator to enable you to get to the git trees.
* Quartus Prime Pro version 23.4

### Set up the Environment


### Build the Golden Hardware Reference Design (GHRD)

This can be built under Windows or Linux. 

Clone the repository. Open a shell (niosv command shell for Windows)

        $ cd $TOP_FOLDER (for Linux) or
        $ git clone https://github.com/ArrowElectronics/ghrd-socfpga ghrd-socfpga
        $ cd axe5_eagle_ghrd

Build the design

        $ Launch Quartus. Open axe5_eagle_top project
        $ Compile the design. 
        $ axe5_eagle_top.sof located in output_files sub-directory





### Build Arm Trusted Firmware

### Build u-boot

### Build the Linux kernel

### Build the SD Card Image

### Create an Integrated SOF file











***

**[Return - Table of Contents](https://github.com/ArrowElectronics/Agilex-5/wiki/Agilex-5-E-Series-AXE5-Eagle-Development-Platform#table-of-contents)**  
**[Return - AXE5-Eagle Platform](https://github.com/ArrowElectronics/Agilex-5/wiki/Agilex-5-E-Series-AXE5-Eagle-Development-Platform)**  
