# AXE5-GoldenEagle Block Diagram

The AXE5-GoldenEagle board contains an SoC FPGA device and many peripheral devices. 

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/GoldenEagle/AXE5-GoldenEagle BD.png" width="600" hspace="30"/>

<br><br>

## Top Board View
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/GoldenEagle/AXE5-GoldenEagle_4 Top_num.png" width="600" hspace="30"/>

<br><br>

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_1.png" width="30" valign="middle" />  [Intel Agilex 5 E-Series SoC]

The initial release of boards will have the Engineering Silicon SoC with a density of 656KLE. When the Production 434KLE device comes out, the board will be shipped with an A5ED043BB32AE4S SoC FPGA.
  - HPS:
    -	Dual ARM&reg; A55 and Dual ARM&reg; A76 CPUs
    -	Up to 1.5 GHz max clock speed
    -	Cortex-A55: 1.333 GHz, 32 KB L1, 128KB L2 Cache
    -	Cortex-A76: 1.6 GHz, 64KB L1, 256KB L2 Cache
    -   2 MB shared L3 Cache
    -	48 Dedicated HPS I/O pins
    -   4 Hard Memory Controllers (LPDDR4, DDR4, LPDDR5)
  - FPGA Fabric:
    - 656,080 Logic Elements (LE)
    - 1,611 (31.46Mb) M20K Memory
    - 11,120 (6.79Mb) MLAB Memory
    - 1,692 18x19 Multipliers 
    - 120 HVIO (1.8V - 3.3V) I/O pins
    - 384 HSIO (1.05V - 1.3V) I/O pins
    - 4 Hard Memory Controllers (LPDDR4, LPDDR5, DDR4), x32
    - 28 MIPI D-PHY channels
    - 24x 28.1Gbps Transceivers
    - 6x PCIe Gen4 Hard blocks
    - 6x 10Gb EMAC Hard IP blocks
    - 2nd generation Intel Hyperflex Core architecture

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_2.png" width="30" valign="middle" />  FPGA [LPDDR4](https://www.micron.com/products/dram/lpdram/part-catalog/mt53e256m32d1ks-046-wt)  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_3.png" width="30" valign="middle" />  HPS [LPDDR4](https://www.micron.com/products/dram/lpdram/part-catalog/mt53e256m32d1ks-046-wt)  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_4.png" width="30" valign="middle" />  [FMC+](https://www.samtec.com/products/asp-184329-01) Connector  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_5.png" width="30" valign="middle" />  CRUVI HS  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_6.png" width="30" valign="middle" />  CRUVI LS  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_7.png" width="30" valign="middle" />  PMOD  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_8.png" width="30" valign="middle" />  [ADIN1300](https://www.analog.com/en/products/adin1300.html) Ethernet PHY  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_9.png" width="30" valign="middle" />  [RJ-45 Ethernet Connector](https://www.molex.com/en-us/products/part-detail/857931006)  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_10.png" width="30" valign="middle" />  USB PHY  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_11.png" width="30" valign="middle" />  USB HUB  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_12.png" width="30" valign="middle" />  dual USB-A Connector  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_13.png" width="30" valign="middle" />  [TFP410](https://www.ti.com/product/TFP410) HDMI Transmitter  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_14.png" width="30" valign="middle" />  HDMI Connector  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_15.png" width="30" valign="middle" />  USBC to UART/JTAG Connector   
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_16.png" width="30" valign="middle" />  FPGA 2x Push Button  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_17.png" width="30" valign="middle" />  HPS 2x Push Button  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_18.png" width="30" valign="middle" />  2x HPS LEDs  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_19.png" width="30" valign="middle" />  4x FPGA RGB LEDs  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_20.png" width="30" valign="middle" />  HPS 2x DIP Switch  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_21.png" width="30" valign="middle" />  FPGA 2x DIP Switch  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_22.png" width="30" valign="middle" />  12 VDC Power Jack  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_23.png" width="30" valign="middle" />  [Si5332A](https://www.skyworksinc.com/en/Products/Timing/Low-Jitter-Clock-Generators/Si5332A-GM3) Programmable Clock Generator  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_24.png" width="30" valign="middle" />  [QSPI](https://www.micron.com/products/nor-flash/serial-nor-flash/part-catalog/mt25qu02gcbb8e12-0sit) for Configuration (back side)  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_25.png" width="30" valign="middle" />  2x 10Gb SFP+ cages  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_26.png" width="30" valign="middle" />  M.2 Connector  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_27.png" width="30" valign="middle" />  PCIe Gen4 x4 Edge Connector   
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_28.png" width="30" valign="middle" />  2x 22-pin FPC MIPI CSI-2 Connectors   
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_29.png" width="30" valign="middle" />  Temperature Sensors (back side)    
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_30.png" width="30" valign="middle" />  CRUVI GTX Connector   
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_31.png" width="30" valign="middle" />  microSD Card Connector  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_32.png" width="30" valign="middle" />  [MAX31760](https://www.analog.com/en/products/max31760.html) Fan-speed Controller and Connector   


<br>

***
**[Return - AXE5-GoldenEagle Development Platform](https://github.com/ArrowElectronics/Agilex-5/wiki/Agilex-5-E-Series-AXE5-GoldenEagle-Development-Platform)**  
**[Return - Developer Resources Page](https://github.com/ArrowElectronics/Agilex-5/wiki/Agilex-5-E-Series-AXE5-GoldenEagle-Development-Platform#developer-starter-guides)**

[Intel Agilex 5 E-Series SoC]: <https://www.intel.com/content/www/us/en/products/docs/programmable/agilex-5-e-series-fpga.html>

