# Under Construction

# Table of Contents
[Overview](#overview)\
[Quick Start Guide](#quick-start-guide)\
[Build Instructions](#build-instructions)\
[Reference Documents](#reference-documents)

## Overview

### PCI Express Topology

PCI Express is a point-to-point, serial interconnect bus with protocol stack that
includes Transaction, Data Link and Physical Layers. The protocol is scalable – from 1
lane to 32 lanes per link, with data on the link serialized and sent from one device to
another. It uses differential signaling with complementary pair of signals for transmit
and receive sides and uses packet-based transactions.
You can use the IPs for PCI Express available in the Quartus® Prime Pro Edition
catalog to implement PCI Express in your designs. A typical topology is shown in the diagram below.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/pcie1.png" width="750"  />

### GTS AXI Streaming IP

The Agilex&trade; 5 FPGA includes GTS high-speed transceivers. The associated GTS AXI Streaming IP is designed to implement a PCIe 4.0 interface in the Agilex 5 device family. The IP configuration support for Agilex 5 device families are detailed in the following table.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/pcie2.png" width="750"  />



The PCIe Endpoint Demo demonstrates communication over a PCIe interface between a host PC and an Agilex&trade; 5E device on the AXE5-Eagle development kit. The Demo was automatically created in Platform Designer and had minor modifications to function on the AXE5-Eagle board. In this example, the Agilex&trade; 5 FPGA is configured as a PCIe Endpoint and contains the following blocks

   - GTS AXI Streaming IP for PCI Express
   - Multi Channel DMA IP for PCI Express

## Quick Start Guide

This _Quick Start Guide_ describes the hardware and software setup needed to run the _PCIe Endpoint demo_.

In this demo configuration, a PCIe Root port communicates with the AXE5-Eagle board as an Endpoint. Both PIO and DMA transactions are demonstrated.

To run the PCIe Endpoint demo, follow the steps below:

[Prerequisites](#prerequisites)

### Prerequisites

* Host machine running Linux. Ubuntu 24.02 required. rollback kernel

1. [Convert the Arrow Blaster to a USB-Blaster III](https://github.com/ArrowElectronics/Agilex-5/wiki/USB-Blaster-III)
1. Install the Quartus Prime Pro Programmer
1. [Configure the Board for the Demo](#configure-the-board-for-the-demo)
1. [Flash the FPGA configuration file](#flash-the-fpga-configuration-file).





## Reference Documents

[GTS AXI Multichannel DMA IP for PCI Express* User Guide](https://www.intel.com/content/www/us/en/docs/programmable/847470/25-1-1/overview-07989.html)

