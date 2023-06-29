# AXE5-Eagle Block Diagram

The AXE5-Eagle board contains an SoC FPGA device and many peripheral devices. The Primary FPGA is the Agilex-5 E-Series SoC.


<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/promo3_BD.png" width="600" hspace="30"/>

<br><br>

## Top Board View Place Holder
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/AXE5-Eagle Top_num.png" width="600" hspace="30"/>

<br><br>

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_1.png" width="30" valign="middle" />  [Intel Agilex 5 E_series SoC]
  - HPS:
    -	Dual ARM&reg; A55 and Dual ARM&reg; A76 CPUs
    -	Up to 800 MHz max clock speed
    -	Cortex-A55: 32 KB L1, 128KB Cache
    -	Cortex-A76: 64KB L1, 256KB Cache
    -   2 MB L3 Cache (shared)
    -	48 Dedicated HPS I/O pins
    -   1 Hard Memory Controller (LPDDR4, DDR4, LDDR5)
  - FPGA Fabric:
    - 434,240 Logic Elements (LE)
    - 1,050 (20.51Mb) M20K Memory
    - 6,720 (4.1Mb) MLAB Memory
    - 1,128 18x19 Multipliers 
    - 120 HVIO (1.8V - 3.3V) I/O pins
    - 384 HSIO (1.05V - 1.3V) I/O pins
    - 4 Hard Memory Controllers (LPDDR4, LPDDR5, DDR4), x32
    - 28 MIPI D-PHY channels
    - 16x 17Gbps Transceivers
    - 4x PCIe Gen4 blocks
    - 4x 1Gb EMACs
    - 2nd generation Intel Hyperflex Core architecture

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_2.png" width="30" valign="middle" />  FPGA LPDDR4  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_3.png" width="30" valign="middle" />  HPS LPDDR4  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_4.png" width="30" valign="middle" />  FMC+ Connector  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_5.png" width="30" valign="middle" />  CRUVI HS  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_6.png" width="30" valign="middle" />  CRUVI LS  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_7.png" width="30" valign="middle" />  microSD  Card Connector  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_8.png" width="30" valign="middle" />  Ethernet PHY  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_9.png" width="30" valign="middle" />  RJ-45 Ethernet Connector  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_10.png" width="30" valign="middle" />  USB PHY  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_11.png" width="30" valign="middle" />  USB HUB  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_12.png" width="30" valign="middle" />  dual USB-A Connector  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_13.png" width="30" valign="middle" />  HDMI Transmitter  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_14.png" width="30" valign="middle" />  HDMI Connector  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_15.png" width="30" valign="middle" />  micro-USB to UART Interface  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_16.png" width="30" valign="middle" />  USB to JTAG and UART  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_17.png" width="30" valign="middle" />  micro-USB to JTAG and UART Connector  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_18.png" width="30" valign="middle" />  HPS Push Button  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_19.png" width="30" valign="middle" />  FPGA Push Button  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_20.png" width="30" valign="middle" />  HPS LEDs  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_21.png" width="30" valign="middle" />  FPGA LEDs  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_22.png" width="30" valign="middle" />  HPS 4-bit DIP Switch  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_23.png" width="30" valign="middle" />  FPGA4-bit DIP Switch  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_24.png" width="30" valign="middle" />  12 VDC Power Jack  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_25.png" width="30" valign="middle" />  Clock Generator  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_26.png" width="30" valign="middle" />  Programmable Clock Generator  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_27.png" width="30" valign="middle" />  QSPI for Configuration  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_28.png" width="30" valign="middle" />  Temperature Sensor  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_29.png" width="30" valign="middle" />  EEPROM  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_30.png" width="30" valign="middle" />  10Gb SFP+ cage  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_31.png" width="30" valign="middle" />  AD5590 16-ch ADC+DAC  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_32.png" width="30" valign="middle" />  PCIe Gen4 x4 Edge Connector  


<br>

***
**[Return to AXE5-Eagle Development Platform](https://github.com/ArrowElectronics/Agilex-5/wiki/Agilex-5-E-Series-AXE5-Eagle-Development-Platform)**  
**[Return to Developer Resources Page](https://github.com/ArrowElectronics/Agilex-5/wiki#developer-resources)**

[Intel Agilex 5 E_series SoC]: <https://www.intel.com/content/www/us/en/products/docs/programmable/agilex-5-e-series-fpga.html>

