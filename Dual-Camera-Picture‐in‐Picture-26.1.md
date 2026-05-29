# Table of Contents
[Quick Start Guide](#quick-start-guide)\
[Build Instructions](#build-instructions)

## Quick Start Guide

This _Quick Start Guide_ describes the architecture of this reference design. It also describes the hardware and software setup needed to run it.

1. [Overview](#overview)
1. [Theory of Operation](#theory-of-operation)
1. Install the Quartus Prime Pro Programmer
1. [Configure the Board for the Demo](#configure-the-board-for-the-demo)
1. [Flash the FPGA configuration file](#flash-the-fpga-configuration-file). 
1. [Run the Demo](#run-the-demo)

## Overview

This reference design demonstrates the Agilex-5 MIPI capabilities. Video from dual ams OSRAM Mira220 cameras enters the Agilex-5 via the MIPI DPHY/CSI-2 and goes though a few Video ISP modules and gets triple-buffered in DDR4 memory. From there it is read, passes through more Video ISP and HDMI transmitter, on its way to an HDMI display.

One of the video streams is displayed on the screen's background. The second video stream is displayed as a Picture-in-Picture (PiP) window moving around the screen and bouncing off its walls.

The Video ISP used is a minimal set necessary to cary the video across. It is not implemented to do any color correction or auto exposure. These tasks are left to the user to add, if they need them.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/Falcon/PiP/falcon_pip_bd.png" width="800" hspace="20"/>
<br>

## Theory of Operation

Both Mira220 cameras are initialized to generate 960x540 (arbitrary 1/4 HD)image at 30fps, in RAW12 format over 2 data lanes running at 900Mbps per lane. MIPI camera data enters the Agilex-5 via the hard DPHY IP then goes thorough the CSI-2 RX IP to be processed and sent out as an axi4 video streaming interface. It passes through a minimal set of Video ISP blocks, namely the White Balance Correction IP and the Demosaic IP which converts the 12-bit Bayer to 24-bit RGB per pixel and flow as 4 pixels in parallel. The axi4 streaming data enters a Scaler IP. For the main background video, it gets scaled to a ful HD format of 1920x1080. For the PiP video, it gets scaled down to an arbitrary 512x300 resolution. From there the corresponding Video Frame Writers stores the frame in 3 rolling buffers located in the DDR4 memory.
<br>

On the output side, there are 2 Video Frame Reader IPs, where each one reads from their designated frame buffers as 1 pixel in parallel. The 2 video streams enter a video mixer which blends the PiP video over the background video. The Clocked Video Output IP generates the proper timing for a 1920x1080 @60fps image. The Full Raster to Clocked Video Converter IP converts the AXI streaming video into 24-bit RGB with Sync signals to be forwarded to the external HDMI transmitter.


<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/Falcon/PiP/falcon_pip_flow_diagram.png" width="800" hspace="20"/><br>

The Camera configuration file used by the Sensor Configuration Tool v1.4 is provided in the ***scripts*** subfolder. The user can modify it to obtain a different resolution. From that tool, a .csv file is exported and edited to look like the .txt file in the same folder. Initialization settings from the .txt file are used to populate the Mira220 .h file in the ***software/mipi_app*** subfolder.

In addition to setting up IP blocks in the Platform Designer tool, the user still does more initialization using a NIOS-V CPU. Moving the PiP window around the screen is done via the NIOS-V code.

<br>

### Block diagram.

The reference design includes:

* Nios&reg; V/m Microcontroller
* Onchip RAM (160KB)
* DDR4 memory
* System ID peripheral
* Mailbox Client
* MIPI DPHY/CSI2
* Video & Vision Processing IP
* Push-Button
* 2x RGB LED
* Light Weight UART

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/Falcon/PiP/falcon_pip_detail_bd.png" width="800" hspace="20"/><br>



## Configure the Board for the Demo

The following components are required for the demo:

* AXE5-Falcon (TEI0183) development board,
* USB C Cable
* 2x ams OSRAM Mira220 cameras
* 2x 15-pin to 22-pin FPC cables
* HDMI Cable
* HDMI Monitor/TV

### Assemble the Hardware

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/Falcon/PiP/falcon_pip_assembly.png" width="400" hspace="20"/><br>

* Plug the USB Cable into J25, the USB C connector.
* Plug the HDMI cable in J7, the HDMI connector.
* Connect an FPC cable between a camera and J8, 22-pin CSI2 connector.
* Connect the other FPC cable between a camera and J9, 22-pin CSI2 connector.


## Flash the FPGA Configuration File

* Download the FPGA jic image [falcon_mipi_pip.jic](https://axe5000.s3.us-east-1.amazonaws.com/QPDS26.1_REL_AGILEX5_REFDES/falcon_mipi_pip.jic)

Open the Quartus Programmer

        $ Tools --> Programmer

Add JTAG Hardware. If the Hardware Setup has 'No hardware'

        $ Press the Hardware Setup button
        $   Double click USB Blaster III, then Press Close
        $ Select the FPGA image and click on the **Change File...** button, 
        $   Navigate to the **output_files/falcon_mipi_pip.jic** file and select it
        $ Check the **Program/Configure** box on the .jic row
        $ Click the Start Button

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/Falcon/PiP/falcon_pip_programmer.png" width="500" hspace="20"/><br>


This will take up to a minute to complete.

## Run the Demo

The demo runs without using a terminal for user interaction, but it is optional to perform other tasks.

### (optional) Open a terminal

         $ Open Tera-Term or equivalent terminal program
         $ set its baud rate to 115200

<img src=".png" width="400" hspace="20"/><br>

Initially, the code displays 16 different colors on the RGB LED. Once it is complete, it reads the System ID peripheral and displays it. It is then held in a while loop forever. Press S2 to invoke the Interrupt Service Routine (ISR) to change the LED color.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/AXE5000/user_app.png" width="400" hspace="20"/><br>

## Build Instructions

[Release Contents](#release-contents)\
[Prerequisites](#prerequisites)\
[Build the Reference Design](#build-the-reference-design)

### Release Contents

#### Latest Source Code Release Contents - Branches and Commit IDs

| __Component__ | __Location__ | __Branch__ | __Tag/Commit ID__ |
| --- | --- | --- | --- |
| GHRD | [https://github.com/ArrowElectronics/refdes-agilex5](https://github.com/ArrowElectronics/refdes-agilex5) | master | [QPDS26.1_REL_GSRD_PR](https://github.com/ArrowElectronics/refdes-agilex5/releases/tag/QPDS26.1_REL_GSRD_PR)/4c386a5259ca487f4fdc80e9d7c9a404b5ec39fc |


### Prerequisites

* Host machine running Windows or Linux.
* Internet connection to download the tools and clone the repositories from github. If you are behind a firewall you will need your system administrator to enable you to get to the git trees.
* Quartus Prime Pro version 26.1 (with NIOS-V license)
* Licenses : 
   * NIOS-V free license
   * CSI-2 and DSI-2 free licenses
   * Video and Vision Processing IP evaluation License
   * Synaptic Labs xSPI IP [License](https://synaptic-labs.com/trial-ip-request/) 
* Ashling RiscFree IDE for Intel FPGAs 26.1, if modifying software

## Build the Reference Design

### Open a niosv shell. 

For Windows: Start --> Altera 26.1.xx Pro Edition --> Nios V Command Shell.

For Linux: Open a shell and then enter niosv-shell at the prompt.

### Set up the Environment

        $ sudo rm -rf agilex_5
        $ mkdir agilex_5
        $ cd agilex_5
        $ export TOP_FOLDER=`pwd`

### Clone the repository

        $ cd $TOP_FOLDER
        $ git clone https://github.com/ArrowElectronics/refdes-agilex5
        $ cd refdes-agilex5/axe5-falcon/falcon_mipi_pip_refdes

### Build the Software

#### Create the User Application

Create the User BSP

        niosv-bsp \
          --create \
          --qsys=./top_system.qsys \
          --quartus-project=./falcon_mipi_pip.qpf \
          --type=hal \
          ./software/mipi_bsp/settings.bsp

Create the project

        niosv-app\
          --bsp_dir=software/mipi_bsp\
          --app_dir=software/mipi_app\
          --srcs=software/mipi_app/niosv_mipi_mira220.c


Create the project Makefile

        cmake \
          -G "Unix Makefiles" \
          -DCMAKE_BUILD_TYPE=Debug\
          -B software/mipi_app/build/Debug\
          -S software/mipi_app

Build the project

        cmake --build software/mipi_app/build/Debug




### Build the Hardware

Compile the Quartus project

        quartus_sh --flow compile falcon_mipi_pip

The following file is created:
* agilex_5/refdes-agilex5/axe5_falcon/falcon_mipi_pip_26.1/output_files/falcon_mipi_pip.sof

### Create the QSPI Flash Image

        quartus_pfg -c ./output_files/falcon_mipi_pip.sof ./output_files/falcon_mipi_pip.jic -o device=MT25QU256 -o flash_loader=A5EE013BB23BE6SCS -o mode=ASX4
 

The following file is created:
* agilex_5/refdes-agilex5/axe5_falcon/falcon_mipi_pip_26.1/output_files/falcon_mipi_pip.jic

<br>  

***

**[Return - Table of Contents](https://github.com/ArrowElectronics/Agilex-5/wiki/Agilex-5-E-Series-AXE5-Falcon-Development-Platform#table-of-contents)**  