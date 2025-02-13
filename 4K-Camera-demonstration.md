

## Introduction



## Quick Start Guide

This _Quick Start Guide_ describes the hardware and software setup needed to run the _4K Camera demo_.


In this demo configuration, the Agilex&reg; 5 E boots a Yocto Linux Distribution which uses a terminal emulator to communicate with the user.

To run the Yocto Linux Command-Line demo, follow the steps below:
1. Install the Quartus Prime Pro Programmer
1. [Prepare and install the SD Card](https://github.com/ArrowElectronics/Agilex-5/wiki/Prepare-and-Install-the-SD-Card-(4K-Camera-24-2)).
1. [Configure the Board for the Demo](#configure-the-board-for-the-demo)
1. [Flash the FPGA configuration file](#flash-the-fpga-configuration-file). 
1. [Connect to the HPS target terminal](#connect-to-the-target-terminal).
1. [Run the demo](#run-the-demo)
1. [Graphical User Interface](#graphical-user-interface)


## Configure the Board for the Demo

The following components are required for the demo:

* [AXE5-Eagle (TEI0185) development kit,](https://www.arrow.com/en/products/axe5-eagle-es/trenz-electronic-gmbh)
* 8GB SD card
* Ethernet cable
* [Bitec DP FMC card](https://bitec-dsp.com/product/fmc-displayport-daughter-card-revision-8/)
* [Raspberry Pi High Quality Camera](https://www.raspberrypi.com/products/raspberry-pi-high-quality-camera/)
* [Ultra Wide-Angle Lens](https://thepihut.com/products/ultra-wide-angle-c-mount-lens-for-raspberry-pi-hq-camera-3-2mm-focal-length)
* [CRUVI ST4 to MIPI FFC Adapter](https://shop.trenz-electronic.de/en/CR00300-01-Camera-Adapter)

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

### Completed Assembly

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/axe5-eagle 4k camera demo.jpg" width="1000" hspace="20"/><br>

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

With the board set up, the HPS Arm processor will start up and boot into an embedded Linux OS. Observe the terminal output and wait for the startup sequence to complete to the Linux prompt.

* At the prompt, type "root," then press enter.
* Next, type "ifconfig" and press enter. This will obtain the device IP address (inet address of eth0), which you will use to connect to the web server running in the FPGA.
* To start the application, type "./VvpIspDemo", then press 'enter'.
* Enter the IP address in a web browser on a device on the same local network to run the application GUI.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/boot_terminal_2.png" width="600" hspace="20"/><br>

## Graphical User Interface

The 4K Camera Demo Design software application has a web-server GUI that is used to demonstrate the features of the design. From a PC connected to the same LAN as the development board, open a web browser and enter the IP address of the board into the address bar.
