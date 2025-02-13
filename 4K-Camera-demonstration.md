## Quick Start Guide

This _Quick Start Guide_ describes the hardware and software setup needed to run the _4K Camera demo_.


In this demo configuration, the Agilex&reg; 5 E boots a Yocto Linux Distribution which uses a terminal emulator to communicate with the user.

To run the Yocto Linux Command-Line demo, follow the steps below:
1. Install the Quartus Prime Pro Programmer
1. [Prepare and install the SD Card](https://github.com/ArrowElectronics/Agilex-5/wiki/Prepare-and-Install-the-SD-Card-(4K-Camera-24-2)).
1. [Configure the Board for the Demo](#configure-the-board-for-the-demo)
1. [Flash the FPGA configuration file](#flash-the-fpga-configuration-file). 
1. [Connect to the HPS target terminal](#connect-to-the-target-terminal).
1. [Boot log](https://github.com/ArrowElectronics/Agilex-5/wiki/Boot-log-24-3)
1. [Access FPGA PIO from Linux](#access-fpga-pio-from-linux)


## Configure the Board for the Demo

The following components are required for the demo:

* AXE5-Eagle (TEI0185) development board,
* 12VDC 40W power supply
* Arrow-USB-Blaster (TEI-0004-02) for downloading to the FPGA
* 2 x micro-USB Cable (one for the Arrow Blaster, one for the HPS UART)
* 8GB SD card

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/yocto-linux.png" width="800" hspace="20"/><br>

Depending on the kit revision, additional components may need to be obtained. Please click on [this link](https://github.com/ArrowElectronics/Agilex-5/wiki/Notes-for-AXE5-Eagle#development-kit-contents) to review.

### Configure the MSEL DIP Switches

The MSEL2 and MSEL1 DIP switches need to be set to the ON position (left) for Boot from QSPI configuration.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/msel_for_qspi_boot.png" width="200" hspace="20"/><br>

### Assemble the Hardware
* Insert the SD card in the J24 cage, on the right hand of the board.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/sdcard_j24.png" width="200" hspace="20"/><br>

* Attach the micro-USB cable to UART (J5) connector
 
 <img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/uart_j5.png" width="200" hspace="20"/><br>

* Plug the Arrow-USB-Blaster (TEI0004-02) into J34 with the USB connector facing to the right.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/arrow-blaster.png" width="200" hspace="20"/><br>

* Connect the power supply to the AXE5-Eagle J29 barrel connector
* Plug the AC-DC adapter into an AC outlet

## Flash the FPGA configuration file

* Download the FPGA jic image [axe5_eagle_top_hps.jic](https://axe5-eagle.s3.us-east-1.amazonaws.com/QPDS24.2_REL_AGILEX5_REFDES/axe5_eagle_top_hps.jic)

Use the Intel Download cable when programming the AXE5-Eagle board from a Linux environment.

The FPGA JTAG chain will expose 1 or 2 devices when auto-detected from the programmer. Follow the appropriate instructions to program the Agilex 5 FPGA for either scenario. 

Open a shell (Nios V Command Shell for Windows)

Determine the number of JTAG devices

        $ jtagconfig
<pre>
One JTAG device
1) Arrow-USB-Blaster [ARA31601-TEI0004]
  0364F0DD   A5E(C065BB32AR0|D065BB32AR0)

Two JTAG devices
1) Arrow-USB-Blaster [ARA31601-TEI0004]
  4BA06477   ARM_CORESIGHT_SOC_600
  0364F0DD   A5E(C065BB32AR0|D065BB32AR0)
</pre>


Option 1: One Device

        $ quartus_pgm -c 1 -m jtag -o "pvi;axe5_eagle_top_hps.jic@1"

Option 2: Two Devices

        $ quartus_pgm -c 1 -m jtag -o "pvi;axe5_eagle_top_hps.jic@2"

Program the device

This will take a few minutes to complete.

## Connect to the target terminal

* A wired Micro USB serial port connection between the host PC and the embedded target is required
* Launch a terminal program (like _Tera Term VT_ or _Putty_) and connect using __serial port__
* Select __115200__ baud
* __[Select the appropriate target COM port](https://superuser.com/questions/1059447/how-to-check-com-ports-in-windows-10)__

## Run the demo

Press the 'NCONFIG' button to boot the demo. This will initiate the following boot process.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/nconfig_button.png" width="300" hspace="20"/><br>

* The Secure Device Manager (SDM) will read the jic file. This contains the FPGA image and the U-boot First Stage Boot Loader (FSBL)
* When the FPGA is configured, the SDM will release the Arm processor cluster in the Hard Processing System (HPS) from reset.
* The Arm processor cluster then boots U-boot and Linux from the SD card
* The Linux password is root

## [Boot log](https://github.com/ArrowElectronics/Agilex-5/wiki/Boot-log-24-3)

## Access FPGA PIO from Linux

RGB_LED2 is connected to a PIO peripheral in the FPGA. This is mapped via the HPS2FPGA Lightweight Bridge (LW HPS2FPGA) to the HPS.

<pre>
The address of the PIO, accessible from the HPS, is 

0x2000 0000       LW HPS2FPGA Bridge address 
+
0x0800 0050       PIO offset address in the FPGA
-----------
0x2800 0050
</pre>

Physical addresses in hardware can be directly read or written from Linux user space using devmem.

Illuminate RGB_LED2 - red

        $ devmem2 0x28000050 w 0x03

Illuminate RGB_LED2 - green

        $ devmem2 0x28000050 w 0x05

Illuminate RGB_LED2 - blue

        $ devmem2 0x28000050 w 0x06

Turn off RGB_LED2

        $ devmem2 0x28000050 w 0x07

RGB_LED2 has been added as a LED device in Linux. This was done with the following [lines of code in the Device Tree]( https://github.com/ArrowElectronics/linux-socfpga/blob/socfpga-6.6.22-lts/arch/arm64/boot/dts/arrow/socfpga_agilex5_axe5_eagle.dts#L69)

View the LEDs as devices

        $ ls /sys/class/leds

Illuminate RGB_LED2 - red

        $ echo 1 > /sys/class/leds/fpga_led2_red/brightness

Turn off RGB_LED2

        $ echo 0 > /sys/class/leds/fpga_led2_red/brightness