## Golden Hardware Reference Design
  
The Golden Hardware Reference Design (GHRD) for the AXE5-Eagle Development Platform provides a starter reference design. It includes a [Platform Designer](https://www.intel.com/content/www/us/en/docs/programmable/683609/24-1/faq.html) reference design that maps a number of HDL based  peripherals to the HPS (Hard Processor System) and the ARM Cortex-76/Cortex-A55 processors. This design is intended as a starting point for new designs.  

## Table of Contents

1. [Prerequisites](#prerequisites)
1. [Release Contents](#release-contents)
1. [Overview](#overview)
  
## Overview
The Golden Hardware Reference Design is an important part of a bootable Linux system and consists of the following components:

   - Hard Processor System (HPS)
      - Dual core Arm Cortex-A76 processor
      - Dual core Arm Cortex-A55 processor
      - HPS Peripherals:
         - SDMMC
         - EMAC
         - USB UART
         - I2C
         - USB 3.1 (2.0 mode)
   - Multi-Ported FrontEnd(MPFE) for HPS External Memory Interface (EMIF)
   - FPGA Peripherals connected to Lightweight HPS-to-FPGA (LWS2F) AXI Bridge and JTAG to Avalon Master Bridge
      - HDMI Video output
      - Two user push-button inputs
      - Two user DIP switch inputs
      - Four user I/O for RGB LED outputs
      - JTAG UART
      - System ID
   - FPGA Peripherals connected to HPS-to-FPGA (S2F) AXI Bridge
      - FPGA External Memory Interface (EMIF)

The GHRD is constructed with hierarchy. There is a top level which instantiates multiple subsystems. These include the following subsystems:
* Board
* Clock
* HPS
* EMIF
* Peripheral
* Video


<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/AXE5-Eagle%20GHRD.png" width="800" /> 

## MPU Address Maps

This section presents the address maps as seen from the MPU .

### HPS-to-FPGA Address Map

The three FPGA windows ([HPS2FPGA](https://www.rocketboards.org/foswiki/Documentation/GHRDForAgilex5FPGAESeries065BPremiumDevelopmentKit#newtopic)) in the MPU address map provide access to 256 GB of FPGA space. First window is 1 GB from 00_4000_0000, second window is 15 GB from 04_4000_0000, third window is 240 GB from 44_0000_0000. The following table lists the offset of each peripheral from the HPS-to-FPGA bridge in the FPGA portion of the SoC.

| __Periheral__ | __Address Offset__ | __Size (bytes)__ | __Attribute__ |
| --- | --- | --- | --- |
| FPGA EMIF | 0x0000_0000 | 1G | LPDDR4 |

### Lightweight HPS-to-FPGA Address Map

The memory map of system peripherals in the FPGA portion of the SoC as viewed by the MPU, which starts at the lightweight HPS-to-FPGA base address 0xFF20_0000, is listed in the following table.

| __Periheral__ | __Address Offset__ | __Size (bytes)__ | __Attribute__ |
| --- | --- | --- | --- |
| sys_id | 0x0100_0060 | 8 | Unique system ID |
| pb | 0x0100_0050 | 16 | DIP switch input |
| dipsw | 0x0100_0040 | 16 | Push button input |
| rgb_led0 | 0x0100_0030 | 16 | RGB LED0 output display |
| rgb_led1 | 0x0100_0020 | 16 | RGB LED0 output display |
| rgb_led2 | 0x0100_0010 | 16 | RGB LED0 output display |
| rgb_led3 | 0x0100_0000 | 16 | RGB LED0 output display |
| onchip_sram | 0x0000_0000 | 32K | On-Chip SRAM |
| hdmi_dmac_0 | 0x0801_0000 | 2K | HDMI DMA Controller |
| axi_hdmi_tx_0 | 0x0800_0000 | 64K | HDMI Transmit IP |

### Interrupt Routing

The HPS exposes 64 interrupt inputs for the FPGA logic. The following table lists the interrupts from soft IP peripherals to the HPS interrupt input interface.

| __Periheral__ | __Interrupt Number__ | __Attribute__ |
| --- | --- | --- |
| axi_dmac_0 | fpga2hps_interrupt[0] | Video DMA Controller |
| dipsw | fpga2hps_interrupt[1] | 2 DIP switch inputs (either edge) |
| jtag_uart | fpga2hps_interrupt[2] | JTAG UART |
| pd | fpga2hps_interrupt[3] | 2 push button (falling edge) |

When __Creating the Design__, a full build should take between 25 to 60 minutes. 

The build will produce the following items:  

| File | Description |  
|------|-------------|
| .sof      |	SRAM Object File - FPGA programming file, resulted from compiling the FPGA hardware project   |  
| Handoff |	Folder containing a description of the hardware to be used by the Preloader Generator |


<br>  
  

***
<br>  