# Under Construction

# Table of Contents
[Quick Start Guide](#quick-start-guide)\
[Build Instructions](#build-instructions)

## Quick Start Guide

This _Quick Start Guide_ describes the hardware and software setup needed to run the _PCIe Endpoint demo_.

In this demo configuration, a PCIe Root port communicates with the AXE5-Eagle board as an Endpoint. Both PIO and DMA transactions are demonstrated.

To run the PCIe Endpoint demo, follow the steps below:

[Prerequisites](#prerequisites)\

### Prerequisites

* Host machine running Linux. Ubuntu 24.02 required. rollback kernel

1. [PCIe Endpoint Overview](#pcie-endpoint-overview)
1. [Convert the Arrow Blaster to a USB-Blaster III](https://github.com/ArrowElectronics/Agilex-5/wiki/USB-Blaster-III)
1. Install the Quartus Prime Pro Programmer
1. [Configure the Board for the Demo](#configure-the-board-for-the-demo)
1. [Flash the FPGA configuration file](#flash-the-fpga-configuration-file).



## PCIe Endpoint Design Overview

The PCIe Endpoint Design demonstrates the PCIe functionality available as Hard IP (HIP) in an Agilex&trade; 5E FPGA.

   - Hard Processor System (HPS)
      - Dual core Arm Cortex-A76 processor
      - Dual core Arm Cortex-A55 processor