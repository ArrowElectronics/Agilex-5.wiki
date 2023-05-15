# Under Construction

# Arrow AXE5300 Development Platform featuring the Intel Agilex&reg; 5 E-Series

# Overview

This site provides content for how to create new FMC Card reference designs or access to completed reference designs for the AXE5300 platform. The AXE5300 features an Intel&reg; Agilex&reg; 5 E-Series SoC FPGA. 

Developers of new FMC Card reference designs are provided with step by step instruction for both hardware and software build flows.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/promo3_main.png" width="500" hspace="30" />

Completed reference designs are provided with a Quick Start guide, Platform Architectural descriptions, and instructions on how to rebuild the design. Complete bootable SD card images are also provided for each reference design. The table below, show a list of the completed designs.

# Table of Contents
1. [Introduction](#introduction) 
1. [Prerequisites for Developers *** Do this first if intentions are to build any of the designs ***](prerequisites-for-developers)
1. [Developer Starter Guides](#developer-starter-guides)
1. [Additional Developer Documentation](#additional-developer-documentation)
1. [Completed Reference Designs](#completed-reference-designs)
1. [Terms of Use](#terms-of-use)

## Introduction
The AXE5300 is an SoC board, based on Intel&reg; Agilex&reg; 5 E-Series SoC FPGA, an ethernet PHY, 1 GB LPDDR4 SDRAM per HPS and FPGA fabric, and one 1Gb Quad SPI Flash memory for configuration and operation, and powerful switching-mode power supplies for all on-board voltages.

### Key Features

#### __SoC FPGA__
- Intel&reg; Agilex&reg; 5 E-Series SoC FPGA (A5ED043BB32AE5S)
- Package: BBGA 1596-pin 32mm x 32mm (B32A)
- Speed Grade: 5
- Temperature: Extended (Tj = 0 °C to 100 °C)
#### __Memory/Storage__
- 1 GB LPDDR4 SDRAM for HPS
- 1 GB LPDDR4 SDRAM for FPGA Fabric
- 1 Gb QSPI for configuration via the SDM
#### __On Board__
- EEPROM
- Temperature Sensor
- LED's & Buttons
#### __Interfaces__
- FMC+ Connector
- 2x CRUVI HS Connector
- 2x CRUVI LS Connector
- JTAG 
- UART via micro USB B Connector (for FPGA)
- UART via micro USB B Connector (for HPS)
- 4 x USB 2.0 Host
- 2x 1Gb Ethernet via RJ45 Connector
- SD Card
- HDMI output
- 2x 10Gb SFP+ cages
#### __Power__
- 12 V Input supply voltage

## Developer Starter Guides

These starter guides help developers through the process of creating their own reference designs for the AXE5300 and act as a starting point for future customization.

* [Golden System Reference Design (GSRD)](https://github.com/ArrowElectronics/Agilex-5/wiki/Home)
* [Add FMC interface support to the GSRD](https://github.com/ArrowElectronics/Agilex-5/wiki/Home)

## Additional Developer Documentation

* [Board Block Diagrams](https://github.com/ArrowElectronics/Agilex-5/wiki/AXE5300-block-diagrams)
* [Board Schematics](https://github.com/ArrowElectronics/data-storm-daq/wiki/TEI0022-schematics)
* [Connector Pinout](https://github.com/ArrowElectronics/data-storm-daq/wiki/DataStorm-DAQ-(TEI0022)-CC-fmc-pinout)
* [DataStorm DAQ (TEI0022) Resources](https://wiki.trenz-electronic.de/display/PD/TEI0022)
* [IIO](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio)
* [LibIIO](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/libiio)
* [IIO Oscilloscope](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio-oscilloscope)

## Completed Reference Designs

The following platforms are ready to be used in their existing state and do not require additional development effort 

* [AD40xx/ADAQ40xx Reference Platform](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Reference-Platform)
* [AD7768 Reference Platform](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768-Reference-Platform)
* [AD7768&hyphen;1 Reference Platform](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Reference-Platform)
* [AD7606B Reference Platform](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7606B-Reference-Platform) 
* [AD738x Reference Platform](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD738x-Reference-Platform) 
* [AD469x Reference Platform](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Reference-Platform) 
* [AD463x Reference Platform](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD463x-Reference-Platform) 
* [ADRV9001/2 Reference Platform](https://github.com/ArrowElectronics/data-storm-daq/wiki/ADRV9002-Reference-Platform) 

## Terms of Use

YOU TAKE ALL SUCH PRODUCTS AND SERVICES “AS-IS” WITHOUT ANY WARRANTY. THERE ARE NO REPRESENTATIONS OR WARRANTIES OF ANY KIND BY SELLER, EXPRESS OR IMPLIED, AS TO THE CONDITION OR PERFORMANCE OF ANY PRODUCTS OR SERVICES, THEIR MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE OR USE, NON-INFRINGEMENT, OR OTHERWISE. SELLER ASSUMES NO RESPONSIBILITY OR LIABILITY FOR SUPPLIERS’ PRODUCT OR SERVICE SPECIFICATIONS OR THE PERFORMANCE OR ADEQUACY OF ANY DESIGN OR SPECIFICATION PROVIDED TO SELLER. 

All rights in intellectual property owned or licensed by Seller or Supplier are hereby reserved and deemed restricted or limited. Seller makes no representation or warranty with respect to such rights and will have no liability in connection with them. You agree to comply with all requirements with regard to any intellectual property (including any requirement to enter into a separate license agreement and prohibitions against duplicating, reverse engineering, or disclosing the same). You shall indemnify Seller against and defend and hold it harmless from all liability, cost, or expense arising out of or relating to any (a) breach or alleged breach of these terms and conditions, (b) allegation or claim, including infringement claims, that arise from Your use of Products or services in combination with other products or services, or (c) alleged or actual infringement of any intellectual property rights provided by You to Seller.

  
<br>  

***

**[Return - Table of Contents](https://github.com/ArrowElectronics/data-storm-daq/wiki#table-of-contents)**  
**[Return - Top of Page](https://github.com/ArrowElectronics/data-storm-daq/wiki)**  

  