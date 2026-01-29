# AXE5-Falcon Connector Pin Assignments

## HDMI Output

The HDMI connector (J11) is driven by an Analog Device [ADV7511W](https://www.analog.com/en/products/adv7511w.html) HDMI Transmitter device.
The ADV7511W is driven from the SoC FPGA with a parallel 24-bit bus and control signals described in the table below.
All signals are driven from HVIO banks powered at 1.8V.

The HDMI I2C signals are driven by the I2C MUX (see TCA9544A above).

| HDMI Signal | FPGA Ball |
| --- | --- |
| HDMI_I2C_SCL | MUX_I2C_SCL (D4) |
| HDMI_I2C_SDA | MUX_I2C_SDA (F4) |
| CEC_CLK | BF25 |
| CT_HPD | BW19 |
| HDMI_CLK | BK31 |
| HDMI_HS | CF12 |
| HDMI_VS | BH19 |
| HDMI_DE | BK19 |
| HDMI_INT | BF16 |
| HDMI_D0 | BF32 |
| HDMI_D1 | CH12 |
| HDMI_D2 | BM22 |
| HDMI_D3 | BF21 |
| HDMI_D4 | BE21 |
| HDMI_D5 | BP22 |
| HDMI_D6 | BR22 |
| HDMI_D7 | BE25 |
| HDMI_D8 | BU22 |
| HDMI_D9 | BW28 |
| HDMI_D10 | BU28 |
| HDMI_D11 | BM31 |
| HDMI_D12 | BR28 |
| HDMI_D13 | BM28 |
| HDMI_D14 | BK28 |
| HDMI_D15 | BH28 |
| HDMI_D16 | BF36 |
| HDMI_D17 | BE43 |
| HDMI_D18 | BU31 |
| HDMI_D19 | BP31 |
| HDMI_D20 | BR31 |
| HDMI_D21 | BF29 |
| HDMI_D22 | BF40 |
| HDMI_D23 | BE29 |


<br>

## RJ-45 Connectors (J4 and J28)

There are 2 RJ-45 Ethernet connectors on the AXE5-Falcon board which are driven by [ADIN1300](https://www.analog.com/en/products/adin1300.html) Ethernet PHY devices.
Each of the PHY devices is driven by the RGMII signals described below.

The RJ45 (J4) is driven from the HPS EMAC2 connected to the HPS MUX and driven at 1.8V logic levels.

| Signal Name | FPGA Ball |
| --- | --- |
| ETH_RST | T124 |
| ETH_MDC | Y132 |
| ETH_MDIO | T127 |
| ETH_TXCK | M127 |
| ETH_TXCTL | K127 |
| ETH_RXCK | M124 |
| ETH_RXCTL | AB127 |
| ETH_TXD0 | K124 |
| ETH_TXD1 | Y127 |
| ETH_TXD2 | F127 |
| ETH_TXD3 | Y124 |
| ETH_RXD0 | H127 |
| ETH_RXD1 | AB124 |
| ETH_RXD2 | F124 |
| ETH_RXD3 | D124 |


The RJ45 (J28) is driven from the FPGA Fabric with HVIO powered by a 1.8V voltage source. This can be driven by HPS EMAC0 (through the FPGA fabric) or by an Ethernet Triple Speed Ethernet (TSE) IP in the FPGA.

The interface to the HPS EMAC0 requires that the __ETH1_RXCK__ and __ETH1_RXD1__ pins are swapped. This is implemented in the AXE5-Falcon-ES release. HPS EMAC0 functionality will not be available with the AXE5-Falcon-ES0 release.


| Signal Name | FPGA Ball |
| --- | --- |
| ETH1_RST | F27|
| ETH1_MDC | G1|
| ETH1_MDIO | J1|
| ETH1_TXCK | F24|
| ETH1_TXCTL | F15|
| ETH1_RXCK | D8|
| ETH1_RXCTL | F18|
| ETH1_TXD0 | H27|
| ETH1_TXD1 | D24|
| ETH1_TXD2 | H18|
| ETH1_TXD3 | D15|
| ETH1_RXD0 | K8|
| ETH1_RXD1 | F8|
| ETH1_RXD2 | H8|
| ETH1_RXD3 | C2|

<br>

## SD Card Connector (J24)

The SD Card interface comes from the HPS MUX pins which are powered by a 1.8V rail.
The SD_DETECT is implemented using a GPIO.
All pins, except SD_DETECT, go through a level translator between the SoC FPGA 1.8V rail to the connector's 3.3V rail.

| Signal Name | FPGA Ball |
| --- | --- |
| SD_CLK | D132 |
| SD_CMD | AB132 |
| SD_DETECT | P124 |
| SD_DAT0 | E135 |
| SD_DAT1 | F132 |
| SD_DAT2 | AA135 |
| SD_DAT3 | V127 |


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



