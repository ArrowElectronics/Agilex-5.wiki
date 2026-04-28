# Under Construction

# Table of Contents
[Quick Start Guide](#quick-start-guide)\
[Build Instructions](#build-instructions)

## Quick Start Guide

This _Quick Start Guide_ describes the hardware and software setup needed to run the Nios&reg; V/g Boot Copier reference design.

To run the Yocto Linux Command-Line demo, follow the steps below:
1. [Overview](#overview)
1. [Theory of Operation](theory-of-operation)
1. Install the Quartus Prime Pro Programmer
1. [Configure the Board for the Demo](#configure-the-board-for-the-demo)
1. [Flash the FPGA configuration file](#flash-the-fpga-configuration-file). 
1. [Run the Demo](#run-the-demo)

## Overview

The Nios V/g processor is a soft-core RISC-V processor implemented across many Altera FPGA family fabrics. Unlike a Hard Processor System (HPS), it has no dedicated boot ROM or autonomous boot hardware. The Agilex 5 family of devices uses a Secure Device Manager (SDM) to configure the fabric. When the SDM releases the processor from reset, it begins executing from wherever its reset vector points. This makes the boot strategy entirely the responsibility of the system designer. 

A common and effective approach for larger embedded designs is the bootcopier pattern: a small, self-contained application pre-initialised into On-Chip Memory (OCM) as part of the FPGA bitstream, which runs immediately at reset and copies the main user application from external QSPI flash into fast external HyperRAM before jumping to it. This pattern is relevant for several practical reasons. OCM is limited in size and cannot hold a large application. HyperRAM offers far greater capacity and bandwidth for a full-featured embedded application, and QSPI flash provides non-volatile persistent storage that survives power cycles. 

The bootcopier bridges all three: it lives in OCM, reads from flash via the SDM mailbox interface (the only path to QSPI available to the Nios V on Agilex 5), copies the application to HyperRAM, and hands off execution cleanly. Understanding how the bootcopier works — including the flash record format, the toolchain steps that produce it, and the cache coherency requirements when the Nios V/g instruction and data caches are enabled — is essential for any engineer deploying a larger Nios V-based application on Agilex 5.

## Theory of Operation

### Block diagram.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/AXE5000/boot_copier.png" width="600" hspace="20"/><br>

The reference design includes

* Nios&reg; V/g Microcontroller
* Onchip RAM (64KB)
* SLL xSPI (HyperRAM) memory controller
* System ID peripheral
* Mailbox Client
* Push-Button
* RGB LED
* Light Weight UART

### Power-on sequence of events.

When power is applied to the Agilex 5 device, the SDM (Secure Device Manager) takes control of the boot process. The SDM is a dedicated hardened processor inside the device whose sole responsibility at this stage is to read the FPGA configuration bitstream from QSPI flash and program the FPGA fabric. Embedded within that bitstream is the pre-initialised OCM containing the bootcopier binary — so by the time the FPGA fabric is fully configured, the bootcopier code is already resident in OCM and ready to execute. The SDM then releases the Nios V/g processor from reset, at which point the processor begins executing from its reset vector, which points to the base of OCM.

The bootcopier runs entirely from OCM and has one job — to locate the user application image in QSPI flash, copy it to HyperRAM, and transfer execution to it. It communicates with the SDM via a mailbox interface to gain access to the QSPI flash, reads a structured image from a known offset in flash, and copies the application binary directly into HyperRAM. Once the copy is complete, the bootcopier performs the necessary cache maintenance operations to ensure the freshly written data is coherent with the instruction fetch path, then jumps to the application entry point in HyperRAM. From that point forward, the user application is in full control of the processor and the system.

SLL xSPI IP description and features

Nios description and features

QSPI contents

OCM contents

## Configure the Board for the Demo

The following components are required for the demo:

* AXE5000 (TEI0181) development board,
* USB C Cable

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/AXE5000/AXE5000.png" width="400" hspace="20"/><br>

### Assemble the Hardware

* Plug the USB Cable into J9, the USB C connector.

## Flash the FPGA Configuration File

* Download the FPGA jic image [axe5000_top.jic](https://axe5-eagle.s3.amazonaws.com/QPDS26.1_REL_AGILEX5_GSRD_PR/axe5000_top.jic)

Open the Quartus Programmer

        $ Tools --> Programmer

### Detect the JTAG chain

        $ Processing --> Auto Detect

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/prog_auto_2_jtag.png" width="400" hspace="20"/><br>

### Flash the QSPI device

This will take a few minutes to complete.

        $ Edit --> Change File. Select axe5000_top.jic
        $ Click the 'Program/Configure' check box.
        $ Processing --> Start

This will take up to a minute to complete.

## Run the Demo

### Open a terminal

         $ Open Tera-Term or equivalent terminal program
         $ set its baud rate to 115200
         $ Press the S1 button to configure the FPGA

Each time S2 is pressed, the readings are refreshed.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/AXE5000/Demo_Accel/accel-temp-power2.png" width="400" hspace="20"/><br>

### Build the Quartus Reference Design

This can be built under Windows or Linux. 

Clone the repository. Open a shell (niosv command shell for Windows)

        $ git clone -b QPDS26.1_REL_GSRD_PR https://github.com/ArrowElectronics/refdes-agilex5 refdes-agilex5
        $ cd refdes-agilex5/axe5000/niosv_qspi_hyperram_refdes

Open Quartus and load the Project located in the folder shown above

        $ File --> Open Project. Select axe5000_top.qpf

Add pin assignments

        $ View --> Console
        $ In the Tcl Console window type 'source sources/axe5000_pin_assignment.tcl' and press Enter

Compile the Quartus project

        $ Processing --> Start Compilation

The following file is created:
* agilex_5/refdes-agilex5/axe5000/accel_temp_refdes/axe5000_top.sof

## Build the Software project

Use the steps detailed in chapter 5 of the [Lab Guide for Lab 2](https://axe5000.s3.us-east-1.amazonaws.com/Workshops/25.1/Lab_2_Introduction_to_FPGA_Simple_Nios_Lab.zip) to build and/or debug the software project. The source code for this project is provided in the software/app directory. Section 5.3.1 does not need to be implemented. 

In section 5.3.2.2 use the following command to create the software project.

        niosv-app --bsp_dir=software/bsp --app_dir=software/app -s=software/app/axe5000_demo_refdes.c

A [script file](https://github.com/ArrowElectronics/refdes-agilex5/blob/main/axe5000/accel_temp_refdes/scripts/scripts.txt) has been provided with useful commands

### Prerequisites

* Review [Getting Started](https://github.com/ArrowElectronics/Agilex-5/wiki/Getting-Started-AXE5000)
* Host machine running Linux or Windows.
* Internet connection to download the tools and clone the repositories from github. If you are behind a firewall you will need your system administrator to enable you to get to the git trees.
* Quartus Prime Pro version 26.1 (with NIOS-V license)
* Ashling RiscFree IDE for Intel FPGAs 26.1, if modifying software

### Set up the Environment

Open a shell (niosv command shell for Windows)

        $ mkdir agilex_5
        $ cd agilex_5



 
<br>  

***

**[Return - Table of Contents](https://github.com/ArrowElectronics/Agilex-5/wiki/Agilex-5-E-Series-AXE5000-Development-Platform#table-of-contents)**  