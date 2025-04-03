

## Introduction

This reference design implements a Nios&trade; V/m Microcontroller. The Nios V/m Microcontroller is a soft core processor developed by Altera based on the RISC-V instruction set.

## Block Diagram

The reference design includes

* Nios V/m Microcontroller
* Onchip RAM (256KB)
* Light-Weight UART
* I2C
* System ID peripheral
* Push-Button
* DIP switches
* Custom PWM

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/AXE5000/Demo_Accel/Accelerometer_temp-power_bd.png" width="700" hspace="20"/><br>

### Prerequisites

* Review [Getting Started](https://github.com/ArrowElectronics/Agilex-5/wiki/Getting-Started-AXE5000)
* Host machine running Linux or Windows.
* Internet connection to download the tools and clone the repositories from github. If you are behind a firewall you will need your system administrator to enable you to get to the git trees.
* Quartus Prime Pro version 25.1 (with NIOS-V license)
* Ashling RiscFree IDE for Intel FPGAs 25.1

### Set up the Environment

Open a shell (niosv command shell for Windows)

        $ mkdir axe5000
        $ cd axe5000

### Build the Quartus Reference Design

This can be built under Windows or Linux. 

Clone the repository. Open a shell (niosv command shell for Windows)

        $ cd axe5000
        $ git clone -b QPDS25.1_QPDS_REL_PR https://github.com/ArrowElectronics/refdes-agilex5 refdes-agilex5
        $ cd refdes-agilex5/axe5000/axe5000_box_refdes

Open Quartus and load the Project located in the folder shown above

        $ File --> Open Project. Select Qpro/axe5000_box.qpf

Add pin assignments

        $ View --> Tcl Console
        $ In the Tcl Console window type 'source sources/AXE5000_pin_assignment.tcl' and press Enter

Compile the Quartus project

        $ Processing --> Start Compilation

The following file is created:
* axe5000/refdes-agilex5/axe5000/axe5000_box_refdes/Qpro/axe5000_box.sof

## Configure the Board for the Demo

The following components are required for the demo:

* AXE5000 (TEI0181) development board,
* USB C Cable

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/AXE5000/AXE5000.png" width="600" hspace="20"/><br>

### Assemble the Hardware

* Plug the USB Cable into J9, the USB C connector.


