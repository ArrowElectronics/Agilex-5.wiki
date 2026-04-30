# Table of Contents
[Quick Start Guide](#quick-start-guide)\
[Build Instructions](#build-instructions)

## Quick Start Guide

This _Quick Start Guide_ describes the architecture of this reference design. It also describes the hardware and software setup needed to run it.

1. [Overview](#overview)
1. [Theory of Operation](#theory-of-operation)
1. [QSPI Flash Layout](#qspi-flash-layout)
1. [HyperRAM](#hyperram)
1. Install the Quartus Prime Pro Programmer
1. [Configure the Board for the Demo](#configure-the-board-for-the-demo)
1. [Flash the FPGA configuration file](#flash-the-fpga-configuration-file). 
1. [Run the Demo](#run-the-demo)

## Overview

## Theory of Operation

### Block diagram.

The reference design includes

* Nios&reg; V/g Microcontroller
* Onchip RAM (64KB)
* SLL xSPI (HyperRAM) memory controller
* System ID peripheral
* Mailbox Client
* Push-Button
* RGB LED
* Light Weight UART

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/AXE5000/boot_copier.png" width="600" hspace="20"/><br>

### Power-on sequence of events.

## HyperRAM

### What Is HyperRAM?

HyperRAM is a low-pin-count DRAM device that uses the HyperBus interface, originally developed by Cypress Semiconductor (now Infineon). It is designed for embedded systems that need significantly more RAM than on-chip memory can provide, but where a full DDR SDRAM controller would be too complex, too power-hungry, or too large in PCB footprint.

### Synaptic Labs

Synaptic Labs developed the xSPI Memory Controller used in this reference design. Click on this [link](https://github.com/ArrowElectronics/Agilex-5/wiki/Synaptic-Laboratories-Ltd) to learn more about their solution.

### Interface Characteristics

HyperRAM connects to the FPGA using a very small number of signals compared to DDR:

Signal | Count | Purpose
-- | -- | --
CK / CK# | 2 | Differential clock
CS# | 1 | Chip select
RWDS | 1 | Read/write data strobe
DQ[7:0] | 8 | Bidirectional data bus
Total | 12 | vs ~40+ for DDR3

The bus is source-synchronous and double-data-rate on the data lines, giving an effective bandwidth of 2 x clock frequency x 8 bits. At 200 MHz this yields 400 MB/s — sufficient for a Nios V/g application processor with instruction and data caches providing the burst access pattern the interface needs.

Nios V application execution</strong> is the primary use case in this system. HyperRAM provides the working memory into which the bootcopier copies the user application binary. With instruction and data caches on the Nios V/g, the bursty nature of cache-line fills maps well onto HyperRAM's pipelined access model, hiding the relatively high initial latency behind the cache hierarchy.

### Virtues for use on AXE5000 Development Kit

<strong>Minimal pin count.</strong> 12 signals versus 40+ for DDR3 is a dramatic reduction. On an FPGA where I/O bank resources are shared with other peripherals, saving 30 pins is significant. It also simplifies PCB layout considerably — HyperRAM requires no complex impedance-matched differential pairs across long traces.

<strong>Simple controller.</strong> The HyperBus protocol is straightforward enough that the controller IP in Platform Designer is compact and consumes far less FPGA fabric than a DDR memory controller. This matters in applications where logic resources are at a premium.

<strong>No training or calibration.</strong> DDR interfaces require complex initialisation sequences, write levelling, read training, and ongoing calibration. HyperRAM requires none of this — it is ready to use after a simple initialisation sequence. This greatly simplifies bring-up and eliminates a common source of board-level debugging pain.

<strong>Single supply voltage.</strong> HyperRAM typically operates at 1.8 V, the same voltage as many FPGA I/O banks, avoiding the need for an additional power rail or level shifters.

<strong>Integrated DRAM and controller in one package.</strong> Unlike DDR which requires a separate external controller, HyperRAM packages the memory array and the interface logic together. The FPGA only needs to implement the HyperBus master side.

<strong>Small PCB footprint.</strong> HyperRAM is available in compact BGA packages as small as 5x5 mm, making it suitable for space-constrained designs where a DDR SODIMM or TSOP package would not fit.

For a Nios V/g processor running a typical embedded application — which is exactly the use case in this system — HyperRAM hits a practical sweet spot: enough capacity for a full application binary plus working data, low enough pin count and controller complexity to be practical in an FPGA design, and fast enough with caching to deliver adequate application performance.

## Configure the Board for the Demo

The following components are required for the demo:

* AXE5000 (TEI0181) development board,
* USB C Cable

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/AXE5000/AXE5000.png" width="400" hspace="20"/><br>

### Assemble the Hardware

* Plug the USB Cable into J9, the USB C connector.

## Flash the FPGA Configuration File

* Download the FPGA jic image [axe5000_top.jic](https://axe5000.s3.us-east-1.amazonaws.com/QPDS26.1_REL_AGILEX5_REFDES/axe5000_top.jic)

Open the Quartus Programmer

        $ Tools --> Programmer

Add JTAG Hardware. If the Hardware Setup has 'No hardware'

 <img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/blaster_setup.png" width="400" hspace="20"/><br>

        $ Press the Hardware Setup button
        $ Double click USB Blaster III. Press Close

 <img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/add_hardware.png" width="400" hspace="20"/><br>

### Flash the QSPI device

Select the A5EC008BM16A device in the topology diagram

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/AXE5000/select_device.png" width="400" hspace="20"/><br>

        $ Edit --> Change File. Select axe5000_top.jic
        $ Click the 'Program/Configure' check box.
        $ Processing --> Start

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/AXE5000/program_configure.png" width="400" hspace="20"/><br>


This will take up to a minute to complete.

## Run the Demo

### Open a terminal

         $ Open Tera-Term or equivalent terminal program
         $ set its baud rate to 115200
         $ Press the S1 button to configure the FPGA

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/AXE5000/axe5000_s1_s2.png" width="400" hspace="20"/><br>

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
* Ashling RiscFree IDE for Intel FPGAs 26.1, if modifying software
* Synaptic Labs xSPI IP [License](https://synaptic-labs.com/trial-ip-request/)

## Build the Reference Design

### Open a niosv shell. 

For Windows: Start --> Altera 26.1.xx Pro Edition --> Nios V Command Shell.

For Linux or WSL: Open a shell and then enter niosv-shell at the prompt.

### Set up the Environment

        $ sudo rm -rf agilex_5
        $ mkdir agilex_5
        $ cd agilex_5
        $ export TOP_FOLDER=`pwd`

### Clone the repository

        $ cd $TOP_FOLDER
        $ git clone https://github.com/ArrowElectronics/refdes-agilex5
        $ cd refdes-agilex5/axe5000/niosv_qspi_hyperram_refdes

### Build the Software

#### Create the Boot Copier Application

Create the Boot Copier BSP

        niosv-bsp \
          ./software/bootcopier_bsp/settings.bsp \
          --create \
          --qsys=./top_system.qsys \
          --quartus-project=./axe5000_top.qpf \
          --type=hal \
          --cpu-instance=niosv_system_0_niosv_g \
          --script=./software/bootcopier_bsp/settings.tcl

Create the project

        niosv-app \
          -b=software/bootcopier_bsp \
          -a=software/bootcopier_app \
          -s=software/bootcopier_app/mailbox_bootloader.c

Create the project Makefile

        cmake \
          -G "Unix Makefiles" \
          -DCMAKE_BUILD_TYPE=Release \
          -B software/bootcopier_app/build/release \
          -S software/bootcopier_app

Build the project

        cmake \
          --build software/bootcopier_app/build/release

Create the OCM payload

        elf2hex software/bootcopier_app/build/release/bootcopier_app.elf \
          -b 0x1000000 \
          -w 32 \
          -e 0x100ffff \
          -o software/bootcopier_app/build/release/niosv_system_0_bootcopier_ocm.hex


#### Create the User Application

Create the User BSP

        niosv-bsp \
          ./software/user_bsp/settings.bsp \
          --create \
          --qsys=./top_system.qsys \
          --quartus-project=./axe5000_top.qpf \
          --type=hal \
          --cpu-instance=niosv_system_0_niosv_g \
          --script=./software/user_bsp/settings.tcl

Create the project

        niosv-app \
          -b=software/user_bsp \
          -a=software/user_app \
          -s=software/user_app/user_application.c

Create the project Makefile

        cmake \
          -G "Unix Makefiles" \
          -DCMAKE_BUILD_TYPE=Release \
          -B software/user_app/build/release \
          -S software/user_app

Build the project

        make \
          -C software/user_app/build/release

Convert the binary to an S record format and add a wrapper to the payload defining the record structure            

        elf2flash \
          --input software/user_app/build/release/user_app.elf \
          --output=software/user_app/build/release/user_app.srec \
          --epcs \
          --offset 0x200000

Convert to a hex file format for deployment to Flash

        riscv32-unknown-elf-objcopy \
          -I srec \
          -O ihex software/user_app/build/release/user_app.srec software/user_app/build/release/user_app.hex

### Build the Hardware

Add pin assignments

        quartus_sh -t sources/axe5000_top.tcl

Compile the Quartus project

        quartus_sh --flow compile axe5000_top

The following file is created:
* agilex_5/refdes-agilex5/axe5000/niosv_qspi_hyperram_refdes/output_files/axe5000_top.sof

### Create the QSPI Flash Image

        quartus_pfg -c axe5000.pfg 

The following file is created:
* agilex_5/refdes-agilex5/axe5000/niosv_qspi_hyperram_refdes/output_files/axe5000_top.jic

<br>  

***

**[Return - Table of Contents](https://github.com/ArrowElectronics/Agilex-5/wiki/Agilex-5-E-Series-AXE5000-Development-Platform#table-of-contents)**  