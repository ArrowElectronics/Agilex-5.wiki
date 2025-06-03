## Introduction

This reference design uses only FPGA fabric resources. A NIOS&reg;V soft core is used to initialize the various IP blocks and drive the demo.
The design uses a Mira-220 RGB MIPI camera from ams OSRAM to capture video in 1600x900 at 60fps rate. The Video is triple-buffered in LPDDR4 then displayed to an HDMI monitor in 1920x1080 at 60fps using the Analog Devices ADV7511 on the board.
There are a few IP blocks from the Altera&reg; [Video and Vision Processing (VVP) Suite] in the video path.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/mira-220_reduced_bd.png" width="700"  />

### Prerequisites

* Review [Getting Started](https://github.com/ArrowElectronics/Agilex-5/wiki/Getting-Started)
* Host machine running Linux or Windows.
* Internet connection to download the tools and clone the repositories from github. If you are behind a firewall you will need your system administrator to enable you to get to the git trees.
* Quartus Prime Pro version 25.1

### Set up the Environment

Open a shell (niosv command shell for Windows)

        $ mkdir axe5_eagle

### Build the Reference Design

This can be built under Windows or Linux. 

Clone the repository. Open a shell (niosv command shell for Windows)

        $ cd axe5_eagle
        $ git clone https://github.com/ArrowElectronics/refdes-agilex5.git
        $ cd refdes-agilex5/axe5_eagle/mipi_hdmi_mira220

Open Quartus and load the Project located in the folder shown above

        $ File --> Open Project. Select Qpro/axe5_eagle_mipi_hdmi.qpf

Compile the Quartus project

        $ Processing --> Start Compilation

The following file is created:
* axe5_eagle/refdes-agilex5/axe5_eagle/mipi_hdmi_mira220/Qpro/axe5_eagle_mipi_hdmi.sof

## Configure the Board for the Demo

The following components are required for the demo:

* AXE5-Eagle (TEI0185) development board,
* 12VDC 40W power supply
* Arrow-USB-Blaster (TEI-0004-02) for downloading to the FPGA
* Trenz Camera Adapter ([Trenz CR00300](https://shop.trenz-electronic.de/en/CR00300-01-Camera-Adapter)).
* ams OSRAM MIRA220_RGB_mini_SB imager board (comes with flat ribbon cable)
* [Lens and Lens holder](https://www.alaudoptics.com/AB04620MG.html)
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/mira-220_assembly.png" width="300" hspace="20" />

* Quartus Prime 25.1 Pro, which is used for the hardware development. 
* Agilex-5 and NIOS-V licenses are necessary but free.
* HDMI cable
* HDMI display monitor or TV

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/mira-220_hardware.png" width="800"  />

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/yocto-linux.png" width="800" hspace="20"/><br>

Depending on the kit revision, additional components may need to be obtained. Please click on [this link](https://github.com/ArrowElectronics/Agilex-5/wiki/Notes-for-AXE5-Eagle#development-kit-contents) to review.

### Assemble the Hardware

* Plug the Arrow-USB-Blaster (TEI0004-02) into J34 with the USB connector facing to the right.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/arrow-blaster.png" width="200" hspace="20"/><br>

* Connect the power supply to the AXE5-Eagle J29 barrel connector
* Plug the AC-DC adapter into an AC outlet

## Program the FPGA configuration file

The FPGA JTAG chain will expose 1 or 2 endpoints when Auto Detected from the programmer. Follow the appropriate instructions to program the Agilex 5 FPGA for either scenario. 

Open the Quartus Programmer

        $ Tools --> Programmer

Detect the JTAG chain

        $ Processing --> Auto Detect

Option 1: One Device

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/prog_auto_1_jtag.png" width="400" hspace="20"/><br>

Option 2: Two Devices

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/prog_auto_2_jtag.png" width="400" hspace="20"/><br>

Select the A5EC065BB32AE4SR0 device in the topology diagram

Program the device

        $ Edit --> Change File. Select output_files/axe5_eagle_top.sof
        $ Click the 'Program/Configure' check box.
        $ Processing --> Start

This will take a few seconds to complete.


## Run the demo

RGB_LED0 will begin cycling through Red --> Green --> Blue when the sof file has been downloaded. Press the FPGA_PB2 button to illuminate RGB_LED1 in green and the FPGA_PB3 button to illuminate RGB_LED1 in blue. 


<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/FPGA_PB2_PB3.png" width="250" hspace="20"/><br>

<br>  

***

[Video and Vision Processing (VVP) Suite]: <https://www.intel.com/content/www/us/en/products/details/fpga/intellectual-property/dsp/video-vision-processing-suite.html>
