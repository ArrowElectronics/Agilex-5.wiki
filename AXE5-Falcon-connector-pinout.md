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

The Quad-USB Type A connectors are driven from a Microchip 4-port USB HUB (USB2514B). This HUB interfaces to the SoC FPGA via USB ULP PHY (USB3320C) interface.

The ULPI signals are connected to the HPS MUX.

USB interface signals:

| Signal Name | FPGA Ball |
| --- | --- |
| USB_STP | BC67 |
| USB_NXT | BA75 |
| USB_DIR | AY67 |
| USB_CLK | BC64 |
| USB_RST | Y75 |
| USB_DATA0 | AN72 |
| USB_DATA1 | AY69 |
| USB_DATA2 | BC71 |
| USB_DATA3 | AU74 |
| USB_DATA4 | AY71 |
| USB_DATA5 | AU75 |
| USB_DATA6 | BC72 |
| USB_DATA7 | BP74 |

<br>

## USB-C (UART) Connector (J25)

J25 is connected to 2 UARTs in the FPGA, one is UART0 of the HPS MUX and the other is an optional debug UART, via an FTDI USB to UART bridge device (FT4232H).

| Signal Name | FPGA Ball |
| --- | --- |
| UART0_TX | AJ84 |
| UART0_RX | AJ75 |
| DBG_TXD | AJ2 |
| DBG_RXD | AJ1 |

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/uart_j5.png" width="300" hspace="10" />

<br>

## MIPI CSI-2

## PMOD

## Pi Hat

## CRUVI LS

## CRUVI HS

### HSX

### HSZ

### HSY


***

**[Return - AXE5-Falcon Development Platform](https://github.com/ArrowElectronics/Agilex-5/wiki/Agilex-5-E-Series-AXE5-Falcon-Development-Platform)**  
**[Return - Developer Resources Page](https://github.com/ArrowElectronics/Agilex-5/wiki/Agilex-5-E-Series-AXE5-Falcon-Development-Platform#additional-developer-documentation)**

[Intel Agilex 5 E_series SoC]: <https://www.intel.com/content/www/us/en/products/docs/programmable/agilex-5-e-series-fpga.html>



