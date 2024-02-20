# Table of Contents
[Development Kit Contents](#development-kit-contents)\
[Required equipment](#required-equipment)\
[Kit status](#kit-status)

## Development Kit Contents

1. AXE5-Eagle-ES0
1. ** Arrow Blaster 
1. Micro USB cable

** Arrow Blaster is compatible with Windows Operating Systems. Not compatible with Linux. If using Linux, use a USB Blaster from Intel

## Required equipment

1. Power supply
1. Ethernet Cable
1. SD card
1. Micro USB Cable

## Kit status

The validated functionality of the AXE5-Eagle-ES0 board is listed below.

| FPGA Features | Validated Hardware Support |Quartus 23.4.1 | 
| --- | --- | --- | 
| Configuration | JTAG, ASx4 | Y |
| Configuration | CvP | N |
| Memory | LPDDR4 x 32 | Y | 
| PCIe | 3.0 EP | N |
| Transceivers | 1x10G PMA-Direct | Y |
| Ethernet | EHIP 10G | N |
| MIPI | MIPI D-PHY  | N |
| FMC ** | Loopback mode  | Y |
| CRUVI HS | Loopback mode  | Y |
| CRUVI LS | Loopback mode  | Y |
| HDMI | FPGA  | In progress |

<br>

** The FMC signals are connected to the High-Speed I/O (HSIO) bank in the FPGA (1.2 or 1.3 Volts). Signals connected via the FMC, from higher voltage I/O devices to the HSIO bank will damage the FPGA. Care must be taken before plugging in FMC cards to the Eagle board.

Mezzanine cards plugged into the Eagle board FMC connector must follow these guidelines.

They use Vadj from the carrier to power level shifters onboard or devices on the mezzanine card are compatible with the HSIO banks I/O standards.


<br>

| HPS Features | Validated Hardware Support |Quartus 23.4.1 | 
| --- | --- | --- | 
| HPS Configuration & HPS EMIF | LPDDR4 x 32, HPS Linux Boot | Y |
| HPS UART | U-Boot, Linux | Y |
| HPS SD | U-Boot, Linux | Y |
| HPS I2C0, I2C1 | U-Boot, Linux | Y |
| HPS I3C | Linux | N |
| HPS EMAC0 | Linux | Y |
| HPS EMAC2 | Linux | In progress |
| HPS USB 3.1 | U-Boot, Linux | Y (2.0 mode only) |
| HPS USB 2.0 | U-Boot, Linux | N |
| HPS LWH2F | U-Boot | Y |
| HPS H2F | U-Boot | Y |
| HPS F2S | U-Boot | Y (w/adapter 64-bit only) |



