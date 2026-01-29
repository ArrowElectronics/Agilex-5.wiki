# AXE5-Falcon Block Diagram

The AXE5-Falcon board contains an SoC FPGA device and many peripheral devices. 

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/Falcon/AXE5-Falcon_Block_Diagram.png" width="600" hspace="30"/>

<br><br>

## Top Board View
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/Falcon/AXE5-Falcon_numbered.png" width="900" hspace="30"/>

<br><br>

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_1.png" width="30" valign="middle" />  [Intel Agilex 5 E-Series SoC]

This board has an A5EE013BB23BE6SCS SoC FPGA.
  - HPS:
    -	Dual ARM&reg; A55 and Dual ARM&reg; A76 CPUs
    -	Up to 1.5 GHz max clock speed
    -	Cortex-A55: 1.333 GHz, 32 KB L1, 128KB L2 Cache
    -	Cortex-A76: 1.6 GHz, 64KB L1, 256KB L2 Cache
    -   1 MB shared L3 Cache
    -	48 Dedicated HPS I/O pins
    -   2 Hard Memory Controllers (LPDDR4, DDR4, LPDDR5)
  - FPGA Fabric:
    - 138,060 Logic Elements (LE)
    - 358 (6.99Mb) M20K Memory
    - 2,340 (1.43Mb) MLAB Memory
    - 376 18x19 Multipliers 
    - 160 HVIO (1.8V - 3.3V) I/O pins
    - 192HSIO (1.05V - 1.3V) I/O pins
    - 2 Hard Memory Controllers (LPDDR4, LPDDR5, DDR4), x32
    - 14 MIPI D-PHY channels
    - 2nd generation Intel Hyperflex Core architecture

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_2.png" width="30" valign="middle" />  Shared HPS/FPGA [DDR4](https://www.micron.com/products/memory/dram-components/ddr4-sdram/part-catalog/part-detail/mt40a512m16tb-062e-r)  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_3.png" width="30" valign="middle" />  microSD Card Connector  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_4.png" width="30" valign="middle" />  CRUVI LS  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_5.png" width="30" valign="middle" />  CRUVI HS  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_6.png" width="30" valign="middle" />  [QSPI](https://www.micron.com/products/storage/nor-flash/serial-nor/part-catalog/part-detail/mt25qu256aba8e12-1sit) for Configuration (back side)  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_7.png" width="30" valign="middle" />  [Si5332B](https://www.skyworksinc.com/en/Products/Timing/Low-Jitter-Clock-Generators/si5332b-gm1) Programmable Clock Generator  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_8.png" width="30" valign="middle" />  USB HUB  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_9.png" width="30" valign="middle" />  USB PHY  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_10.png" width="30" valign="middle" />  dual USB-A Connector  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_11.png" width="30" valign="middle" />  [TFP410PAP](https://www.ti.com/product/TFP410/part-details/TFP410PAP) HDMI Transmitter  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_12.png" width="30" valign="middle" />  HDMI Connector  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_13.png" width="30" valign="middle" />  FT4232H JTAG/UART   
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_14.png" width="30" valign="middle" />  USB-C to UART Connector   
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_15.png" width="30" valign="middle" />  [KSZ9031](https://www.microchip.com/en-us/product/KSZ9031) Ethernet PHY  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_16.png" width="30" valign="middle" />  [RJ-45 Ethernet Connector](https://app.adam-tech.com/products/download/data_sheet/204014/mtj-88sx1-fsd-pg-l35-m357y-data-sheet.pdf)  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_17.png" width="30" valign="middle" />  4x FPGA RGB LEDs  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_18.png" width="30" valign="middle" />  2x HPS Green LEDs  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_19.png" width="30" valign="middle" />  HPS 2x Push Button  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_20.png" width="30" valign="middle" />  FPGA 2x Push Button  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_21.png" width="30" valign="middle" />  40-pin PiHat header  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_22.png" width="30" valign="middle" />  Dual-Row PMOD  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_23.png" width="30" valign="middle" />  Fan Connector  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_24.png" width="30" valign="middle" />  HPS 2x DIP Switch  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_25.png" width="30" valign="middle" />  FPGA 4x DIP Switch  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_26.png" width="30" valign="middle" />  [MAX31760](https://www.analog.com/en/products/max31760.html) Fan-speed Controller   
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_27.png" width="30" valign="middle" />  I2C Mux   
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_28.png" width="30" valign="middle" />  EEPROMs   
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_29.png" width="30" valign="middle" />  Power Modules   
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_30.png" width="30" valign="middle" />  Reset Buttons   
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_31.png" width="30" valign="middle" />  22-pin MIPI CSI-2 Connectors   
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_32.png" width="30" valign="middle" />  12 VDC Power Jack  


<br>

***
**[Return - AXE5-Falcon Development Platform](https://github.com/ArrowElectronics/Agilex-5/wiki/Agilex-5-E-Series-AXE5-Falcon-Development-Platform)**  
**[Return - Developer Resources Page](https://github.com/ArrowElectronics/Agilex-5/wiki/Agilex-5-E-Series-AXE5-Falcon-Development-Platform#developer-starter-guides)**

[Intel Agilex 5 E-Series SoC]: <https://www.intel.com/content/www/us/en/products/docs/programmable/agilex-5-e-series-fpga.html>

