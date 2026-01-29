# AXE5-Falcon Connector Pin Assignments

## HDMI Output

The HDMI connector (J7) is driven by a Texas Instruments [TFP410PAP](https://www.ti.com/product/TFP410/part-details/TFP410PAP) HDMI Transmitter device.
The TFP410PAP is driven from the SoC FPGA with a parallel 24-bit bus and control signals described in the table below.
All signals are driven from HVIO banks powered at 1.8V.

The HDMI I2C signals are driven by the I2C MUX (see TCA9544A above).

| HDMI Signal | FPGA Ball |
| --- | --- |
| HDMI_SCL | CR8 |
| HDMI_SDA | DD3 |
| CT_HPD | DN2 |
| HDMI_PD | DM2 |
| HDMI_HTPLG | DF3 |
| HDMI_CLK | CE19 |
| HDMI_HS | DH1 |
| HDMI_VS | DC1  |
| HDMI_DE | DE1 |
| HDMI_D0 | DH2 |
| HDMI_D1 | DC2 |
| HDMI_D2 | CV4 |
| HDMI_D3 | CV6  |
| HDMI_D4 | CV11 |
| HDMI_D5 | CV14 |
| HDMI_D6 | CV16 |
| HDMI_D7 | CV19|
| HDMI_D8 | CR11 |
| HDMI_D9 | CR14 |
| HDMI_D10 | CR19 |
| HDMI_D11 | CH16 |
| HDMI_D12 | CH19 |
| HDMI_D13 | CH14 |
| HDMI_D14 | CG23 |
| HDMI_D15 | CE14 |
| HDMI_D16 | CG26 |
| HDMI_D17 | CD23 |
| HDMI_D18 | CH4 |
| HDMI_D19 | CA23 |
| HDMI_D20 | BV11 |
| HDMI_D21 | BV19 |
| HDMI_D22 | BV16 |
| HDMI_D23 | BV14 |


<br>

## RJ-45 Connectors (J4 and J28)

There is 1 RJ-45 Ethernet connector on the AXE5-Falcon board which is driven by [KSZ9031](https://www.microchip.com/en-us/product/KSZ9031) Gigabit Ethernet PHY device.
The PHY device is driven by the RGMII signals described below.

The KSX9031 is driven from the HPS EMAC2 connected to the HPS MUX and driven at 1.8V logic levels.

| Signal Name | FPGA Ball |
| --- | --- |
| ETH_RST | P75 |
| ETH_MDC | AK67 |
| ETH_MDIO | U74|
| ETH_TXCK | L75 |
| ETH_TXCTL | N72|
| ETH_RXCK | N71 |
| ETH_RXCTL | AD72 |
| ETH_TXD0 | F75 |
| ETH_TXD1 | AD71 |
| ETH_TXD2 | F74 |
| ETH_TXD3 | AA71 |
| ETH_RXD0 | K71 |
| ETH_RXD1 | AK71 |
| ETH_RXD2 | C74 |
| ETH_RXD3 | D71 |

<br>

## SD Card Connector (J24)

The SD Card interface comes from the HPS MUX pins which are powered by a 1.8V rail.
The SD_DETECT is implemented using an HPS GPIO.
All pins, except SD_DETECT, go through a level translator between the SoC FPGA 1.8V rail to the connector's 3.3V rail.

| Signal Name | FPGA Ball |
| --- | --- |
| SD_CLK | AC74 |
| SD_CMD | AK69 |
| SD_DETECT | P74 |
| SD_DAT0 | AF75 |
| SD_DAT1 | AC75 |
| SD_DAT2 | AN64 |
| SD_DAT3 | Y74 |


## USB Type-A

The Quad-USB Type A connectors are driven from a Microchip 4-port USB HUB (USB5734T). This HUB interfaces to the SoC FPGA via USB ULP PHY (USB3320C) and a PIPE3 interfaces.

The ULPI signals are connected to the HPS MUX and the PIPE3 is connected to transceiver L1C_CH1

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/USB_Block_Diagram.png" width="600" hspace="10" />

USB interface signals:

| Signal Name | FPGA Ball |
| --- | --- |
| USB_STP | L135 |
| USB_NXT | AD134 |
| USB_DIR | J135 |
| USB_CLK | P132 |
| USB_RST | B134 |
| USB_DATA0 | AD135 |
| USB_DATA1 | M132 |
| USB_DATA2 | K132 |
| USB_DATA3 | AG129 |
| USB_DATA4 | J134 |
| USB_DATA5 | AG120 |
| USB_DATA6 | G134 |
| USB_DATA7 | G135 |
| USB_SSTX_P | GTSL1C_TX_CH2P (AN129) |
| USB_SSTX_N | GTSL1C_TX_CH2N (AN126) |
| USB_SSRX_P | GTSL1C_RX_CH2P (AM135) |
| USB_SSRX_N | GTSL1C_RX_CH2N (AM133) |


<br>

## USB-C (UART) Connector (J5)

J5 is connected to UART0 of the HPS MUX via an FTDI USB to UART bridge device (FT234XD).

| Signal Name | FPGA Ball |
| --- | --- |
| UART0_TX | W134 |
| UART0_RX | AK115 |

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/uart_j5.png" width="300" hspace="10" />


## Debug UART Connector (J34)

The 10-pin JTAG header provides a UART COM port into the FPGA fabric via the Arrow USB Blaster.
These pins are connected to a 1.8V bank.

| Signal Name | FPGA Ball |
| --- | --- |
| DBG_TXD | BK22|
| DBG_RXD | CH4|

<br>

***

**[Return - AXE5-Falcon Development Platform](https://github.com/ArrowElectronics/Agilex-5/wiki/Agilex-5-E-Series-AXE5-Falcon-Development-Platform)**  
**[Return - Developer Resources Page](https://github.com/ArrowElectronics/Agilex-5/wiki/Agilex-5-E-Series-AXE5-Falcon-Development-Platform#additional-developer-documentation)**

[Intel Agilex 5 E_series SoC]: <https://www.intel.com/content/www/us/en/products/docs/programmable/agilex-5-e-series-fpga.html>



