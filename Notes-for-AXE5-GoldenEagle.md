# Table of Contents
[Kit Revisions](#kit-revisions)\
[Development Kit Contents](#development-kit-contents)\
[Development Kit status](#development-kit-status)

<br>

## Kit Revisions

1. AXE5-GoldenEagle-ES0 (PCB Revision: TEI0185-02)
1. AXE5-GoldenEagle-ES  (PCB Revision: TEI0185-03)

<br>

## Development Kit Contents

<br>

| Item | AXE5-GoldenEagle-ES0 | AXE5-GoldenEagle-ES |
| --- | --- | --- |
| Arrow Blaster (1) | Y | Y | 
| Micro USB cable (Arrow Blaster) | N | Y |
| Micro USB cable (HPS UART) | N | Y |
| Power supply (2) | N | Y |
| Cooling fan (3) | N | N |
| Heatsink (4) | N | Y |
| Ethernet Cable | N | N |
| SD card (5) | N | N |

(1) Arrow Blaster is compatible with Windows Operating Systems. Not compatible with Linux. If using Linux, use an Intel FPGA Download Cable II.
If the Quartus programmer tool is unable to detect the Arrow USB Blaster, follow the instructions in section "Installing Instruction of the newest version" from the following. <https://wiki.trenz-electronic.de/display/PD/Arrow+USB+Programmer#ArrowUSBProgrammer-InstallingInstructionofthenewestversion>

(2) 12V, 40W, 2.5mm barrel. 

(3) Manufacturer: Same Sky

Part number: CFM-3010B-1130-373-22 (customized fan for AXE5-GoldenEagle: CFM-3010B-1130-373-22-C1)
4 wire (GND, VCC, Tach, PWM) 12V - Can be ordered separately.


(4) Manufacturer: Advanced Thermal Solutions Inc. (ATS)

Part number: ATS-61325W-C2-R0
MaxiGrip clip mounting

(5) 8GB SD card

## Development Kit status

<br>

The current status of the development kit is listed below.

| FPGA Features | Validated Hardware Support | AXE5-GoldenEagle-ES0/AXE5-GoldenEagle-ES | 
| --- | --- | --- | 
| Configuration | JTAG, ASx4 | Y |
| Configuration | CvP | N |
| FPGA EMIF | LPDDR4 x 32 | Y |
| PCIe | Gen4 x4, Gen3 x4 Endpoint | Y **** |
| Transceivers | 1x10G PMA-Direct | Y |
| SFPA *** | EHIP 10G | Y |
| SFPB *** | EHIP 10G | Y |
| MIPI | MIPI D-PHY  | Y |
| MIPI | CSI-2 RX | Y |
| FMC ** | Loopback mode  | Y |
| CRUVI HS | CRUVI adapter  | Y |
| CRUVI LS | CRUVI adapter  | Y |
| HDMI | FPGA  | Y |

<br>

** The FMC signals are connected to the High-Speed I/O (HSIO) bank in the FPGA (1.2 or 1.3 Volts). 

**FMC Mezzanine cards plugged into the GoldenEagle board FMC connector must be FMC compliant.**

*** SFPA & SFPB are driven by transceivers located in FPGA bank 1C. Only one 10G Ethernet Hard IP (EHIP) is available in bank 1. Use soft 10G EHIP IP to drive the second SFP.

**** The current cascading of the power supplies affects the availability of the clocking structure required for reliable PCIe operation after power-on. While the functionality has been verified, the Production revision GoldenEagle board will be modified to address this.

<br>

| HPS Features | Validated Hardware Support | AXE5-GoldenEagle-ES0 / AXE5-GoldenEagle-ES |
| --- | --- | --- | 
| HPS EMIF | LPDDR4 x 32 | Y |
| HPS UART | U-Boot, Linux | Y |
| HPS SD | U-Boot, Linux | Y |
| HPS I2C0, I2C1 | U-Boot, Linux | Y |
| HPS I3C | Linux | N |
| HPS EMAC0 | Linux | Y ** |
| HPS EMAC2 | Linux | Y |
| HPS USB 3.1 | U-Boot, Linux | Y |
| HPS USB 2.0 | U-Boot, Linux | N |
| HPS LWH2F | U-Boot | Y |
| HPS H2F | U-Boot | Y |
| HPS F2S | U-Boot | Y |
| HPS F2H | | Y |

<br>
**  HPS EMAC0 functionality available at 10M/100M bit rates.








