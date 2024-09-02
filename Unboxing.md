The AXE5-Eagle Development Kit comes with shown components in the box.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/unboxing.png" width="800" valign="middle" />

<br><br>

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_1.png" width="30" valign="middle" />  AXE5-Eagle Board   
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_2.png" width="30" valign="middle" />  Passive Heatsink with clip   
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_3.png" width="30" valign="middle" />  2x Micro-USB Cables   
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_4.png" width="30" valign="middle" />  AC to 12VDC Power Adapter   
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_5.png" width="30" valign="middle" />  CRUVI mounting screws   
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/common/dot_6.png" width="30" valign="middle" />  TEI0004 Arrow Blaster   

[Watch the unboxing Video](https://github.com/ArrowElectronics/Agilex-5/wiki/AXE5%E2%80%90Eagle-unboxing)


The AXE5-Eagle development board is shipped with a default power-on "Blinky LED" demonstration. Follow the instructions listed below to view the demonstration.

## Configure the Board

The following components are required for the demo:

* AXE5-Eagle (TEI0185) development board,
* 12VDC 40W power supply

Depending on the kit revision, additional components may need to be obtained. Please click on [this link](https://github.com/ArrowElectronics/Agilex-5/wiki/Notes-for-AXE5-Eagle#required-equipment) to review.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/yocto-linux.png" width="800" hspace="20"/><br>


### Configure the MSEL DIP Switches

The MSEL2 and MSEL1 DIP switches need to be set to the ON position (left) for Boot from QSPI configuration.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/msel_for_qspi_boot.png" width="200" hspace="20"/><br>

### Run the demonstration.

Apply power to the board. There are four RGB LEDs placed in the four corners of the board. When power is applied they will begin flashing.

The brightness of the LEDs can be modified. 

* Press FPGAPB2 to decrease the brightness
* Press FPGAPB3 to increase the brightness

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/fpga_pb2_3.png" width="200" hspace="20"/><br>



