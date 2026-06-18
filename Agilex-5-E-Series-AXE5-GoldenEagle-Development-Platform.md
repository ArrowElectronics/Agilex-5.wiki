# Arrow AXE5-GoldenEagle Development Platform featuring the [Altera&reg; Agilex&trade; 5 E-Series](https://www.intel.com/content/www/us/en/products/details/fpga/agilex/5.html)

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/read_getting_started.png" width="500"  />

# Table of Contents
1. [Overview](#overview)
1. [Introduction](#introduction) 
1. [Getting Started](https://github.com/ArrowElectronics/Agilex-5/wiki/Getting-Started)
1. [Unboxing](https://github.com/ArrowElectronics/Agilex-5/wiki/Unboxing)
1. [Reference Designs](#reference-designs)
1. [Demonstrations](#demonstrations)
1. [Workshops](https://github.com/ArrowElectronics/Agilex-5/wiki/Workshops)
1. [Partner Solutions](https://github.com/ArrowElectronics/Agilex-5/wiki/Partner-Solutions)
1. [Documentation](#developer-documentation)
1. [USB Blaster III](https://github.com/ArrowElectronics/Agilex-5/wiki/USB-Blaster-III)
1. [Notes](https://github.com/ArrowElectronics/Agilex-5/wiki/Notes-for-AXE5-GoldenEagle)
1. [Terms of Use](#terms-of-use)

<!--
1. [Tutorials](https://github.com/ArrowElectronics/Agilex-5/wiki/tutorials)
-->



# Overview

This Arrow Electronics full-featured development kit uses the latest Altera&reg; Agilex&trade; 5 E-series, Group A SoC FPGA.

Arrow’s Devkit enables customers to evaluate the features of the Agilex&trade; 5 E and speed up their development. With the FMC and CRUVI LS/HS connectors, various adapter boards can be connected, to add more peripherals.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/AXE5-GoldenEagle_3 Angle with logos.png" width="800" hspace="30" />

Completed reference designs are provided with a Quick Start guide, and instructions on how to rebuild the design. Complete bootable SD card images are also provided for each reference design.

## Introduction
The AXE5-GoldenEagle is an SoC board, based on Altera&reg; Agilex&trade; 5 E-Series SoC FPGA.

### Key Features

#### __SoC FPGA__
- Altera&reg; Agilex&trade; 5 E-Series SoC FPGA (A5ED065BB32AE4S)
- Package: BGA 1596-pin 32mm x 32mm (B32A)
- Speed Grade: 4
- Temperature: Extended (Tj = 0 °C to 100 °C)
#### __Memory/Storage__
- 1 GB LPDDR4 SDRAM for HPS
- 1 GB LPDDR4 SDRAM for FPGA Fabric
- 2 Gb QSPI for configuration via the SDM
- microSD Card cage connected to the HPS
#### __On Board__
- EEPROM
- 2x Temperature Sensors
- LED's & Buttons
#### __Interfaces__
- FMC+ Connector
- 2x CRUVI HS Connector
- 2x CRUVI LS Connector
- JTAG 
- UART via JTAG header (for FPGA)
- UART via micro USB B Connector (for HPS)
- 4-port USB HUB supporting 2.0 or 3.1 devices
- 2x 1Gb Ethernet via RJ45 Connector
- microSD connector
- HDMI output
- 2x 10Gb SFP+ cages
- RGB LEDs
- Push-Buttons
- DIP Switches

#### __Power__
- 12 V Input supply voltage

## Reference Designs

The following platforms are ready to be used in their existing state and do not require additional development effort

* [First Agilex 5 Reference Design](https://github.com/ArrowElectronics/Agilex-5/wiki/First-Agilex5-Reference-Design)
* [Golden Hardware Reference Design (GHRD)](https://github.com/ArrowElectronics/Agilex-5/wiki/The-Golden-Hardware-Reference-Design)
* [Command-line Linux](https://github.com/ArrowElectronics/Agilex-5/wiki/Command-Line-Linux)
* [Programming Heatsink Fan Controller](https://github.com/ArrowElectronics/Agilex-5/wiki/Programming-heatsink-fan-controller)
* [MIPI camera -> HDMI](https://github.com/ArrowElectronics/Agilex-5/wiki/Mira%E2%80%90220-camera-to-HDMI-display)
* [PCIe Endpoint](https://github.com/ArrowElectronics/Agilex-5/wiki/PCIe-Endpoint)

## Demonstrations

The demonstration designs listed below have been developed by Arrow and our partners to highlight the capabilities and features of the Agilex&trade; 5 family of FPGAs.

* [4K Camera](https://github.com/ArrowElectronics/Agilex-5/wiki/4K-Camera-demonstration)



<!--
* [Desktop Linux](https://github.com/ArrowElectronics/Agilex-5/wiki/AXE5-GoldenEagle-Desktop-Quick-Start-Guide)
* [MIPI Camera with HDMI Display](https://github.com/ArrowElectronics/Agilex-5/wiki/AXE5-GoldenEagle-MIPI-Quick-Start-Guide)
* [MLE SmartNIC](https://github.com/ArrowElectronics/Agilex-5/wiki/MLE_SmartNIC)
-->

<!--
SJK Tutorial
* [Golden Hardware Reference Design (GHRD)](https://github.com/ArrowElectronics/Agilex-5/wiki/Golden-Hardware-Reference-Design)
-->

## Developer Documentation

* [AXE5-GoldenEagle User Guide](https://github.com/ArrowElectronics/Agilex-5/wiki/AXE5-GoldenEagle-User-Guide)
* [Board Block Diagrams](https://github.com/ArrowElectronics/Agilex-5/wiki/AXE5-GoldenEagle-block-diagrams)
* [Board Schematics](https://github.com/ArrowElectronics/Agilex-5/wiki/TEI00185-G1E13-schematics)
* [Board Assembly Diagram](https://github.com/ArrowElectronics/Agilex-5/wiki/TEI00185-G1E13-assembly)
* [Board Bill of Materials](https://github.com/ArrowElectronics/Agilex-5/wiki/TEI00185-G1E13-bill-of-materials)
* [Connector Pinouts](https://github.com/ArrowElectronics/Agilex-5/wiki/AXE5-GoldenEagle-connector-pinout)
* [Agilex&trade; 5 E-Series Resources](https://github.com/ArrowElectronics/Agilex-5/wiki/Resources)


<br><br>

## Terms of Use

YOU TAKE ALL SUCH PRODUCTS AND SERVICES “AS-IS” WITHOUT ANY WARRANTY. THERE ARE NO REPRESENTATIONS OR WARRANTIES OF ANY KIND BY SELLER, EXPRESS OR IMPLIED, AS TO THE CONDITION OR PERFORMANCE OF ANY PRODUCTS OR SERVICES, THEIR MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE OR USE, NON-INFRINGEMENT, OR OTHERWISE. SELLER ASSUMES NO RESPONSIBILITY OR LIABILITY FOR SUPPLIERS’ PRODUCT OR SERVICE SPECIFICATIONS OR THE PERFORMANCE OR ADEQUACY OF ANY DESIGN OR SPECIFICATION PROVIDED TO SELLER. 

All rights in intellectual property owned or licensed by Seller or Supplier are hereby reserved and deemed restricted or limited. Seller makes no representation or warranty with respect to such rights and will have no liability in connection with them. You agree to comply with all requirements with regard to any intellectual property (including any requirement to enter into a separate license agreement and prohibitions against duplicating, reverse engineering, or disclosing the same). You shall indemnify Seller against and defend and hold it harmless from all liability, cost, or expense arising out of or relating to any (a) breach or alleged breach of these terms and conditions, (b) allegation or claim, including infringement claims, that arise from Your use of Products or services in combination with other products or services, or (c) alleged or actual infringement of any intellectual property rights provided by You to Seller.

  
<br>  

***

**[Return - Table of Contents](https://github.com/ArrowElectronics/Agilex-5/wiki/Agilex-5-E-Series-AXE5-GoldenEagle-Development-Platform#table-of-contents)**  
**[Return - AXE5-GoldenEagle Platform](#arrow-axe5-eagle-development-platform-featuring-the-intel-agilex-5-e-series)**  

  