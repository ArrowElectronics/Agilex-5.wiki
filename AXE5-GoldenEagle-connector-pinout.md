# AXE5-GoldenEagle Connector Pin Assignments

## FMC+ Connector
The FMC+ is a High Serial Pin Connector (HSPC) with 560 pins arranged in a 14x40 array. Only the colored signal boxes listed in the diagram below are connected to the Agilex 5.

A mezzanine board with an FMC HSPC (red region) can be used if the user doesn't need the signals in column L.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/fmc_pin_array.png" width="900" hspace="10" />

The connector image and a tabular pin assignment are shown below:

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/FMC+.png" width="600" hspace="10" />

### FMC+ (J3) Pinout

___Note:___ The LA00-LA33 pins are connected to an HSIO bank on the Agilex-5. This bank can only be powered by a 1.2V or 1.3V power source. If using the LA00-LA33 pins as differential pairs, the VCCIO must be set to 1.3V via a DIP switch S10. For 1.3V, The FMC_ADJ DIP switch should be in the ON position as shown below.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/GoldenEagle/FMC_VADJ_DIP.png" width="300" hspace="10" />


|FMC+ Pin | FPGA Ball | Signal Name | VCCIO|
| --- | --- | --- | --- |
|A1 | | GND ||
|A2 | GTSR4B_RX_CH1P (BD1) | DP1_M2C_P | CML|
|A3 | GTSR4B_RX_CH1N (BD3) | DP1_M2C_N | CML|
|A4 | | GND ||
|A5 | | GND ||
|A6 | GTSR4B_RX_CH2P (BB1) | DP2_M2C_P | CML|
|A7 | GTSR4B_RX_CH2N (BB3) | DP2_M2C_N | CML|
|A8 | | GND ||
|A9 | | GND ||
|A10 | GTSR4B_RX_CH3P (AY1) | DP3_M2C_P | CML|
|A11 | GTSR4B_RX_CH3N (AY3) | DP3_M2C_N | CML|
|A12 | | GND ||
|A13 | | GND ||
|A14 | GTSR4C_RX_CH0P (AV1) | DP4_M2C_P | CML|
|A15 | GTSR4C_RX_CH0N (AV3) | DP4_M2C_N | CML|
|A16 | | GND ||
|A17 | | GND ||
|A18 | GTSR4C_RX_CH1P (AT1) | DP5_M2C_P | CML|
|A19 | GTSR4C_RX_CH1N (AT3) | DP5_M2C_N | CML|
|A20 | | GND ||
|A21 | | GND ||
|A22 | GTSR4B_TX_CH1P (BC7) | DP1_C2M_P | CML|
|A23 | GTSR4B_TX_CH1N (BC10) | DP1_C2M_N | CML|
|A24 | | GND ||
|A25 | | GND ||
|A26 | GTSR4B_TX_CH2P (BA7) | DP2_C2M_P | CML|
|A27 | GTSR4B_TX_CH2N (BA10) | DP2_C2M_N | CML|
|A28 | | GND ||
|A29 | | GND ||
|A30 | GTSR4B_TX_CH3P (AW7) | DP3_C2M_P | CML|
|A31 | GTSR4B_TX_CH3N (AW10) | DP3_C2M_N | CML|
|A32 | | GND ||
|A33 | | GND ||
|A34 | GTSR4C_TX_CH0P (AU7) | DP4_C2M_P | CML|
|A35 | GTSR4C_TX_CH0N (AU10) | DP4_C2M_N | CML|
|A36 | | GND ||
|A37 | | GND ||
|A38 | GTSR4C_TX_CH1P (AR7) | DP5_C2M_P | CML|
|A39 | GTSR4C_TX_CH1N (AR10) | DP5_C2M_N | CML|
|A40 | | GND ||

|FMC+ Pin | FPGA Ball | Signal Name | VCCIO|
| --- | --- | --- | --- |
|B1 | | CLK_DIR ||
|B2 | | GND ||
|B3 | | GND ||
|B4 | | ||
|B5 | | ||
|B6 | | GND ||
|B7 | | GND ||
|B8 | | ||
|B9 | | ||
|B10 | | GND ||
|B11 | | GND ||
|B12 | GTSR4C_RX_CH3P (AM1) | DP7_M2C_P | CML|
|B13 | GTSR4C_RX_CH3N (AM3) | DP7_M2C_N | CML|
|B14 | | GND ||
|B15 | | GND ||
|B16 | GTSR4C_RX_CH2P (AP1) | DP6_M2C_P | CML|
|B17 | GTSR4C_RX_CH2N (AP3) | DP6_M2C_N | CML|
|B18 | | GND ||
|B19 | | GND ||
|B20 | REFCLK_GTSR4C_CH1P (AP16) | GBTCLK1_M2C_P | CML|
|B21 | REFCLK_GTSR4C_CH1N (AP21) | GBTCLK1_M2C_N | CML|
|B22 | | GND ||
|B23 | | GND ||
|B24 | | ||
|B25 | | ||
|B26 | | GND ||
|B27 | | GND ||
|B28 | | ||
|B29 | | ||
|B30 | | GND ||
|B31 | | GND ||
|B32 | GTSR4C_TX_CH3P (AL7) | DP7_C2M_P | CML|
|B33 | GTSR4C_TX_CH3N (AL10) | DP7_C2M_N | CML|
|B34 | | GND ||
|B35 | | GND ||
|B36 | GTSR4C_TX_CH2P (AN7) | DP6_C2M_P | CML|
|B37 | GTSR4C_TX_CH2N (AN10) | DP6_C2M_N | CML|
|B38 | | GND ||
|B39 | | GND ||
|B40 | | 3P3V | 3.3V|

|FMC+ Pin | FPGA Ball | Signal Name | VCCIO|
| --- | --- | --- | --- |
|C1 | | GND ||
|C2 | GTSR4B_TX_CH0P (BE7) | DP0_C2M_P | CML|
|C3 | GTSR4B_TX_CH0N (BE10) | DP0_C2M_N | CML|
|C4 | | GND ||
|C5 | | GND ||
|C6 | GTSR4B_RX_CH0P (BF1) | DP0_M2C_P | CML|
|C7 | GTSR4B_RX_CH0N (BF3) | DP0_M2C_N | CML|
|C8 | | GND ||
|C9 | | GND ||
|C10 | CK8 | LA06_P | FMC_ADJ*|
|C11 | CL6 | LA06_N | FMC_ADJ*|
|C12 | | GND ||
|C13 | | GND ||
|C14 | CL20 | LA10_P | FMC_ADJ*|
|C15 | CK20 | LA10_N | FMC_ADJ*|
|C16 | | GND ||
|C17 | | GND ||
|C18 | BE46 | LA14_P | FMC_ADJ*|
|C19 | BF46 | LA14_N | FMC_ADJ*|
|C20 | | GND ||
|C21 | | GND ||
|C22 | BK49 | LA18_P | FMC_ADJ*|
|C23 | BM49 | LA18_N | FMC_ADJ*|
|C24 | | GND ||
|C25 | | GND ||
|C26 | CC52 | LA27_P | FMC_ADJ*|
|C27 | CA52 | LA27_N | FMC_ADJ*|
|C28 | | GND ||
|C29 | | GND ||
|C30 | | FMC_SCL | 3.3V|
|C31 | | FMC_SDA | 3.3V|
|C32 | | GND ||
|C33 | | GND ||
|C34 | | GND (GA0) ||
|C35 | | 12P0V | 12.0V|
|C36 | | GND ||
|C37 | | 12P0V | 12.0V|
|C38 | | GND ||
|C39 | | 3P3V | 3.3V|
|C40 | | GND ||
* FMC_ADJ Voltage : 1.2V/1.3V depending on SEL_FMC_ADJ setting of S10D (pin4-5) . S10B OFF = 1.2V, S7B ON = 1.3V

|FMC+ Pin | FPGA Ball | Signal Name | VCCIO|
| --- | --- | --- | --- |
|D1 | PG_GROUP3 (3.3V rail) | PG_C2M ||
|D2 | | GND ||
|D3 | | GND ||
|D4 | REFCLK_GTSR4B_CH1P (AV16) | GBTCLK0_M2C_P | CML|
|D5 | REFCLK_GTSR4B_CH1N (AV21) | GBTCLK0_M2C_N | CML|
|D6 | | GND ||
|D7 | | GND ||
|D8 | CF22 | LA01_P | FMC_ADJ*|
|D9 | CH22 | LA01_N | FMC_ADJ*|
|D10 | | GND ||
|D11 | CH31 | LA05_P | FMC_ADJ*|
|D12 | CF31 | LA05_N | FMC_ADJ*|
|D13 | | GND ||
|D14 | CK17 | LA09_P | FMC_ADJ*|
|D15 | CL17 | LA09_N | FMC_ADJ*|
|D16 | | GND ||
|D17 | BF57 | LA13_P | FMC_ADJ*|
|D18 | BF53 | LA13_N | FMC_ADJ*|
|D19 | | GND ||
|D20 | BR41 | LA17_P | FMC_ADJ*|
|D21 | BU41 | LA17_N | FMC_ADJ*|
|D22 | | GND ||
|D23 | BW49 | LA23_P | FMC_ADJ*|
|D24 | CA49 | LA23_N | FMC_ADJ*|
|D25 | | GND ||
|D26 | BM52 | LA26_P | FMC_ADJ*|
|D27 | BP52 | LA26_N | FMC_ADJ*|
|D28 | | GND ||
|D29 | | FMC_TCK ||
|D30 | | FMC_TDI ||
|D31 | | FMC_TDO ||
|D32 | | 3.3V_AUX | 3.3V|
|D33 | | FMC_TMS ||
|D34 | GND | FMC_TRST_L ||
|D35 | | GND ||
|D36 | | 3P3V | 3.3V|
|D37 | | GND ||
|D38 | | 3P3V | 3.3V|
|D39 | | GND ||
|D40 | | 3P3V | 3.3V|
* FMC_ADJ Voltage : 1.2V/1.3V depending on SEL_FMC_ADJ setting of S10D (pin4-5) . S10B OFF = 1.2V, S7B ON = 1.3V

|FMC+ Pin | FPGA Ball | Signal Name | VCCIO|
| --- | --- | --- | --- |
|E1 | | GND ||
|E2 | | ||
|E3 | | ||
|E4 | | GND ||
|E5 | | GND ||
|E6 | | ||
|E7 | | ||
|E8 | | GND ||
|E9 | | ||
|E10 | | ||
|E11 | | GND ||
|E12 | | ||
|E13 | | ||
|E14 | | GND ||
|E15 | | ||
|E16 | | ||
|E17 | | GND ||
|E18 | | ||
|E19 | | ||
|E20 | | GND ||
|E21 | | ||
|E22 | | ||
|E23 | | GND ||
|E24 | | ||
|E25 | | ||
|E26 | | GND ||
|E27 | | ||
|E28 | | ||
|E29 | | GND ||
|E30 | | ||
|E31 | | ||
|E32 | | GND ||
|E33 | | ||
|E34 | | ||
|E35 | | GND ||
|E36 | | ||
|E37 | | ||
|E38 | | GND ||
|E39 | | VADJ ||
|E40 | | GND ||

|FMC+ Pin | FPGA Ball | Signal Name | VCCIO|
| --- | --- | --- | --- |
|F1 | | PG_M2C ||
|F2 | | GND ||
|F3 | | GND ||
|F4 | | ||
|F5 | | ||
|F6 | | GND ||
|F7 | | ||
|F8 | | ||
|F9 | | GND ||
|F10 | | ||
|F11 | | ||
|F12 | | GND ||
|F13 | | ||
|F14 | | ||
|F15 | | GND ||
|F16 | | ||
|F17 | | ||
|F18 | | GND ||
|F19 | | ||
|F20 | | ||
|F21 | | GND ||
|F22 | | ||
|F23 | | ||
|F24 | | GND ||
|F25 | | ||
|F26 | | ||
|F27 | | GND ||
|F28 | | ||
|F29 | | ||
|F30 | | GND ||
|F31 | | ||
|F32 | | ||
|F33 | | GND ||
|F34 | | ||
|F35 | | ||
|F36 | | GND ||
|F37 | | ||
|F38 | | ||
|F39 | | GND ||
|F40 | | VADJ ||

|FMC+ Pin | FPGA Ball | Signal Name | VCCIO|
| --- | --- | --- | --- |
|G1 | | GND ||
|G2 | REFCLK_GTSR4C_RX_P (AT16) | FMC_CK1_M2C_P | CML|
|G3 | REFCLK_GTSR4C_RX_N (AT21) | FMC_CK1_M2C_N | CML|
|G4 | | GND ||
|G5 | | GND ||
|G6 | CF19 | LA00_P | FMC_ADJ*|
|G7 | CC19 | LA00_N | FMC_ADJ*|
|G8 | | GND ||
|G9 | CC28 | LA03_P | FMC_ADJ*|
|G10 | CF28 | LA03_N | FMC_ADJ*|
|G11 | | GND ||
|G12 | CL14 | LA08_P | FMC_ADJ*|
|G13 | CL11 | LA08_N | FMC_ADJ*|
|G14 | | GND ||
|G15 | BH38 | LA12_P | FMC_ADJ*|
|G16 | BH41 | LA12_N | FMC_ADJ*|
|G17 | | GND ||
|G18 | BF50 | LA16_P | FMC_ADJ*|
|G19 | BE50 | LA16_N | FMC_ADJ*|
|G20 | | GND ||
|G21 | CA38 | LA20_P | FMC_ADJ*|
|G22 | BW38 | LA20_N | FMC_ADJ*|
|G23 | | GND ||
|G24 | CF49 | LA22_P | FMC_ADJ*|
|G25 | CH49 | LA22_N | FMC_ADJ*|
|G26 | | GND ||
|G27 | CL51 | LA25_P | FMC_ADJ*|
|G28 | CK54 | LA25_N | FMC_ADJ*|
|G29 | | GND ||
|G30 | CK33 | LA29_P | FMC_ADJ*|
|G31 | CL30 | LA29_N | FMC_ADJ*|
|G32 | | GND ||
|G33 | CK39 | LA31_P | FMC_ADJ*|
|G34 | CL39 | LA31_N | FMC_ADJ*|
|G35 | | GND ||
|G36 | CL42 | LA33_P | FMC_ADJ*|
|G37 | CK45 | LA33_N | FMC_ADJ*|
|G38 | | GND ||
|G39 | | VADJ ||
|G40 | | GND ||
* FMC_ADJ Voltage : 1.2V/1.3V depending on SEL_FMC_ADJ setting of S10D (pin4-5) . S10B OFF = 1.2V, S7B ON = 1.3V

|FMC+ Pin | FPGA Ball | Signal Name | VCCIO|
| --- | --- | --- | --- |
|H1 | | VREF_A_M2C ||
|H2 | | PRSNT_M2C_L ||
|H3 | | GND ||
|H4 | REFCLK_GTSR4B_RX_P (AY16) | FMC_CK0_M2C_P | CML|
|H5 | REFCLK_GTSR4B_RX_N (AY21) | FMC_CK0_M2C_N | CML|
|H6 | | GND ||
|H7 | CC22 | LA02_P | FMC_ADJ*|
|H8 | CA22 | LA02_N | FMC_ADJ*|
|H9 | | GND ||
|H10 | CA31 | LA04_P | FMC_ADJ*|
|H11 | CC31 | LA04_N | FMC_ADJ*|
|H12 | | GND ||
|H13 | CK11 | LA07_P | FMC_ADJ*|
|H14 | CL8 | LA07_N | FMC_ADJ*|
|H15 | | GND ||
|H16 | CL23 | LA11_P | FMC_ADJ*|
|H17 | CK26 | LA11_N | FMC_ADJ*|
|H18 | | GND ||
|H19 | BE64 | LA15_P | FMC_ADJ*|
|H20 | BF64 | LA15_N | FMC_ADJ*|
|H21 | | GND ||
|H22 | CK66| LA19_P | FMC_ADJ*|
|H23 | CL70| LA19_N | FMC_ADJ*|
|H24 | | GND ||
|H25 | BR38 | LA21_P | FMC_ADJ*|
|H26 | BU38 | LA21_N | FMC_ADJ*|
|H27 | | GND ||
|H28 | CF52 | LA24_P | FMC_ADJ*|
|H29 | CH52 | LA24_N | FMC_ADJ*|
|H30 | | GND ||
|H31 | BP41 | LA28_P | FMC_ADJ*|
|H32 | BM41 | LA28_N | FMC_ADJ*|
|H33 | | GND ||
|H34 | CK35 | LA30_P | FMC_ADJ*|
|H35 | CL35 | LA30_N | FMC_ADJ*|
|H36 | | GND ||
|H37 | CK48 | LA32_P | FMC_ADJ*|
|H38 | CL45 | LA32_N | FMC_ADJ*|
|H39 | | GND ||
|H40 | | VADJ ||
* FMC_ADJ Voltage : 1.2V/1.3V depending on SEL_FMC_ADJ setting of S10D (pin4-5) . S10B OFF = 1.2V, S7B ON = 1.3V

|FMC+ Pin | FPGA Ball | Signal Name | VCCIO|
| --- | --- | --- | --- |
|J1 | | GND ||
|J2 | | ||
|J3 | | ||
|J4 | | GND ||
|J5 | | GND ||
|J6 | | ||
|J7 | | ||
|J8 | | GND ||
|J9 | | ||
|J10 | | ||
|J11 | | GND ||
|J12 | | ||
|J13 | | ||
|J14 | | GND ||
|J15 | | ||
|J16 | | ||
|J17 | | GND ||
|J18 | | ||
|J19 | | ||
|J20 | | GND ||
|J21 | | ||
|J22 | | ||
|J23 | | GND ||
|J24 | | ||
|J25 | | ||
|J26 | | GND ||
|J27 | | ||
|J28 | | ||
|J29 | | GND ||
|J30 | | ||
|J31 | | ||
|J32 | | GND ||
|J33 | | ||
|J34 | | ||
|J35 | | GND ||
|J36 | | ||
|J37 | | ||
|J38 | | GND ||
|J39 | | VIO_B_M2C ||
|J40 | | GND ||

|FMC+ Pin | FPGA Ball | Signal Name | VCCIO|
| --- | --- | --- | --- |
|K1 | | VREF_B_M2C ||
|K2 | | GND ||
|K3 | | GND ||
|K4 | | ||
|K5 | | ||
|K6 | | GND ||
|K7 | | ||
|K8 | | ||
|K9 | | GND ||
|K10 | | ||
|K11 | | ||
|K12 | | GND ||
|K13 | | ||
|K14 | | ||
|K15 | | GND ||
|K16 | | ||
|K17 | | ||
|K18 | | GND ||
|K19 | | ||
|K20 | | ||
|K21 | | GND ||
|K22 | | ||
|K23 | | ||
|K24 | | GND ||
|K25 | | ||
|K26 | | ||
|K27 | | GND ||
|K28 | | ||
|K29 | | ||
|K30 | | GND ||
|K31 | | ||
|K32 | | ||
|K33 | | GND ||
|K34 | | ||
|K35 | | ||
|K36 | | GND ||
|K37 | | ||
|K38 | | ||
|K39 | | GND ||
|K40 | | VIO_B_M2C |  |

|FMC+ Pin | FPGA Ball | Signal Name | VCCIO|
| --- | --- | --- | --- |
|L1 | | RES1 ||
|L2 | | GND ||
|L3 | | GND ||
|L4 | | ||
|L5 | | ||
|L6 | | GND ||
|L7 | | GND ||
|L8 | | ||
|L9 | | ||
|L10 | | GND ||
|L11 | | GND ||
|L12 | | ||
|L13 | | ||
|L14 | | GND ||
|L15 | | GND ||
|L16 | FMC_SYNC_C2M_P (CH41) | SYNC_C2M_P | FMC_ADJ*|
|L17 | FMC_SYNC_C2M_N (CF41) | SYNC_C2M_N | FMC_ADJ*|
|L18 | | GND ||
|L19 | | GND ||
|L20 | FMC_REFCK_C2M_P (BE61) | REFCLK_C2M_P | FMC_ADJ*|
|L21 | FMC_REFCK_C2M_N (BE57) | REFCLK_C2M_N | FMC_ADJ*|
|L22 | | GND ||
|L23 | | GND ||
|L24 | FMC_REFCK_M2C_P (CH38) | REFCLK_M2C_P | FMC_ADJ*|
|L25 | FMC_REFCK_M2C_N (CF38) | REFCLK_M2C_N | FMC_ADJ*|
|L26 | | GND ||
|L27 | | GND ||
|L28 | FMC_SYNC_M2C_P (BH49) | SYNC_M2C_P | FMC_ADJ*|
|L29 | FMC_SYNC_M2C_N (BH52) | SYNC_M2C_N | FMC_ADJ*|
|L30 | | GND ||
|L31 | | GND ||
|L32 | | RES2 ||
|L33 | | RES3 ||
|L34 | | GND ||
|L35 | | GND ||
|L36 | | 12P0V | 12.0V|
|L37 | | 12P0V | 12.0V|
|L38 | | GND ||
|L39 | | GND ||
|L40 | | 12P0V | 12.0V|

|FMC+ Pin | FPGA Ball | Signal Name | VCCIO|
| --- | --- | --- | --- |
|M1 | | GND ||
|M2 | | ||
|M3 | | ||
|M4 | | GND ||
|M5 | | GND ||
|M6 | | ||
|M7 | | ||
|M8 | | GND ||
|M9 | | GND ||
|M10 | | ||
|M11 | | ||
|M12 | | GND ||
|M13 | | GND ||
|M14 | | ||
|M15 | | ||
|M16 | | GND ||
|M17 | | GND ||
|M18 | | ||
|M19 | | ||
|M20 | | GND ||
|M21 | | GND ||
|M22 | | ||
|M23 | | ||
|M24 | | GND ||
|M25 | | GND ||
|M26 | | ||
|M27 | | ||
|M28 | | GND ||
|M29 | | GND ||
|M30 | | ||
|M31 | | ||
|M32 | | GND ||
|M33 | | GND ||
|M34 | | ||
|M35 | | ||
|M36 | | GND ||
|M37 | | GND ||
|M38 | | ||
|M39 | | ||
|M40 | | GND ||

|FMC+ Pin | FPGA Ball | Signal Name | VCCIO|
| --- | --- | --- | --- |
|Z1 | 3.3V pullup | PRSNT_M2C_L ||
|Z2 | | GND ||
|Z3 | | GND ||
|Z4 | | ||
|Z5 | | ||
|Z6 | | GND ||
|Z7 | | GND ||
|Z8 | | ||
|Z9 | | ||
|Z10 | | GND ||
|Z11 | | GND ||
|Z12 | | ||
|Z13 | | ||
|Z14 | | GND ||
|Z15 | | GND ||
|Z16 | | ||
|Z17 | | ||
|Z18 | | GND ||
|Z19 | | GND ||
|Z20 | | ||
|Z21 | | ||
|Z22 | | GND ||
|Z23 | | GND ||
|Z24 | | ||
|Z25 | | ||
|Z26 | | GND ||
|Z27 | | GND ||
|Z28 | | ||
|Z29 | | ||
|Z30 | | GND ||
|Z31 | | GND ||
|Z32 | | ||
|Z33 | | ||
|Z34 | | GND ||
|Z35 | | GND ||
|Z36 | | ||
|Z37 | | ||
|Z38 | | GND ||
|Z39 | | GND ||
|Z40 | | 3P3V ||

|FMC+ Pin | FPGA Ball | Signal Name | VCCIO|
| --- | --- | --- | --- |
|Y1 | | GND ||
|Y2 | | ||
|Y3 | | ||
|Y4 | | GND ||
|Y5 | | GND ||
|Y6 | | ||
|Y7 | | ||
|Y8 | | GND ||
|Y9 | | GND ||
|Y10 | | ||
|Y11 | | ||
|Y12 | | GND ||
|Y13 | | GND ||
|Y14 | | ||
|Y15 | | ||
|Y16 | | GND ||
|Y17 | | GND ||
|Y18 | | ||
|Y19 | | ||
|Y20 | | GND ||
|Y21 | | GND ||
|Y22 | | ||
|Y23 | | ||
|Y24 | | GND ||
|Y25 | | GND ||
|Y26 | | ||
|Y27 | | ||
|Y28 | | GND ||
|Y29 | | GND ||
|Y30 | | ||
|Y31 | | ||
|Y32 | | GND ||
|Y33 | | GND ||
|Y34 | | ||
|Y35 | | ||
|Y36 | | GND ||
|Y37 | | GND ||
|Y38 | | ||
|Y39 | | ||
|Y40 | | GND ||

<br>

## SFP+ Connector

There are 2x SFP+ connectors on the AXE5-GoldenEagle board and they are both connected to the same IO bank on the SoC FPGA. However, an HSIO bank can support only 1x 10Gb Ethernet Hard IP per bank. This means that if the user needs to use both 10Gb Ethernet ports, one will have to use a Soft IP.

___Note:___ The SFP Control pins are connected to an HSIO banks on the Agilex-5. These bank can only be powered by a 1.2V or 1.3V power source. The Bank VCCIO must be set to either 1.2V or 1.3V via a DIP switch S10. For 1.3V, The CRUVI_VADJ_T or CRUVI_VADJ_B DIP switch should be in the ON (closed) position as shown below.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/GoldenEagle/CRUVI_VADJ_DIP.png" width="300" hspace="10" />


The SFP+ control signals go through a 1.2V to 3.3V level translator between the SoC FPGA and the connector. Similarly, the MUX_I2C signals go through a 1.8V to 3.3V level translation through the I2C MUX.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/GoldenEagle/mux_i2c_u57.png" width="400" hspace="10" />

<br>
<br>

| SFPA Signal | FPGA Ball | VCCIO |
| --- | --- | --- |
| SFPA_TX_DIS| Y77 | VIO_CRUVI_B |
| SFPA_TX_FAULT | Y74 | VIO_CRUVI_B  |
| SFPA_RS1 | AG83 | VIO_CRUVI_B  |
| SFPA_RS0 | B73 | VIO_CRUVI_B  |
| SFPA_LOS | A76 | VIO_CRUVI_B  |
| SFPA_M-DEF0 | A80 | VIO_CRUVI_B  |
| SFPA_SDA* | MUX_I2C_SDA (F4) | 1.8V |
| SFPA_SCL* | MUX_I2C_SCL (D4) | 1.8V |
| SFPA_TD_P | GTSL1A_TX_CH3P (BG129) |  |
| SFPA_TD_N | GTSL1A_TX_CH3N (BG126) |  |
| SFPA_RD_P | GTSL1A_RX_CH3P (BF135) |  |
| SFPA_RD_N | GTSL1A_RX_CH3N (BF133) |  |

<br>

| SFPB Signal | FPGA Ball | VCCIO |
| --- | --- | --- |
| SFPB_TX_DIS| AC50 | VIO_CRUVI_T |
| SFPB_TX_FAULT | AG61 | VIO_CRUVI_T |
| SFPB_RS1 | AC53 | VIO_CRUVI_T |
| SFPB_RS0 | A66 | VIO_CRUVI_B   |
| SFPB_LOS | A85 | VIO_CRUVI_B  |
| SFPB_M-DEF0 | Y58 | VIO_CRUVI_T |
| SFPB_SDA* | MUX_I2C_SDA (F4) | 1.8V |
| SFPB_SCL* | MUX_I2C_SCL (D4) | 1.8V |
| SFPB_TD_P | GTSL1C_TX_CH3P (AL129) |  |
| SFPB_TD_N | GTSL1C_TX_CH3N (AL126) |  |
| SFPB_RD_P | GTSL1C_RX_CH3P (AK135) |  |
| SFPB_RD_N | GTSL1C_RX_CH3N (AK133) |  |

*Note: The user must set up the TCA9544A I2C MUX to select the appropriate SFP+ port to communicate with.

<br>

## HDMI Output

The HDMI connector (J11) is driven by a Texas Instruments [TFP410](https://www.ti.com/product/TFP410) HDMI Transmitter device.
The TFP410is driven from the SoC FPGA with a parallel 24-bit bus and control signals described in the table below.
All signals are driven from HVIO banks powered at 1.8V.

The HDMI I2C signals are driven by the I2C MUX (see TCA9544A above).

| HDMI Signal | FPGA Ball |
| --- | --- |
| HDMI_I2C_SCL | MUX_I2C_SCL (D4) |
| HDMI_I2C_SDA | MUX_I2C_SDA (F4) |
| SDA_A | CF9 |
| SCL_A | BW19 |
| HDMI_CLK | BK31 |
| HDMI_HS | CF12 |
| HDMI_VS | BH19 |
| HDMI_DE | BK19 |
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

There are 2 RJ-45 Ethernet connectors on the AXE5-GoldenEagle board which are driven by [ADIN1300](https://www.analog.com/en/products/adin1300.html) Ethernet PHY devices.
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

The interface to the HPS EMAC0 requires that the __ETH1_RXCK__ and __ETH1_RXD1__ pins are swapped. This is implemented in the AXE5-GoldenEagle-ES release. HPS EMAC0 functionality will not be available with the AXE5-GoldenEagle-ES0 release.


| Signal Name | FPGA Ball |
| --- | --- |
| ETH1_RST | C2|
| ETH1_MDC | G1|
| ETH1_MDIO | J1|
| ETH1_TXCK | D8|
| ETH1_TXCTL | K8|
| ETH1_RXCK | F8|
| ETH1_RXCTL | H8|
| ETH1_TXD0 | F27|
| ETH1_TXD1 | F24|
| ETH1_TXD2 | H22|
| ETH1_TXD3 | D24|
| ETH1_RXD0 | H18|
| ETH1_RXD1 | D15|
| ETH1_RXD2 | F18|
| ETH1_RXD3 | F15|

<br>

## SD Card Connector (J24)

The SD Card interface comes from the HPS MUX pins which are powered by a 1.8V rail.
The SD_DETECT is implemented using a GPIO.
All pins, except SD_VSEL_1V8, go through a level translator between the SoC FPGA 1.8V rail to the connector's selectable 3.3V/1.8V rail.

| Signal Name | FPGA Ball | Function |
| --- | --- | --- |
| SD_CLK | D132 | SD Clock |
| SD_CMD | AB132 | SD Command |
| SD_DAT0 | E135 | SD DATA 0 |
| SD_DAT1 | F132 | SD DATA 1 |
| SD_DAT2 | AA135 | SD DATA 2 |
| SD_DAT3 | V127 | SD DATA 3 |
| SD_VSEL_1V8 | P124 | HPS GPIO1_IO10, 0 -> SDIO_VCCB=3.3V, 1 -> SDIO_VCCB=1.8V |

<br>

## PCIex4 Edge Connector (J1)

The PCIe on the AXE5-GoldenEagle is implemented as x4 Gen4 endpoint. The Agilex-5 is capable of supporting root port as well.
The transceivers driving the data bus are powered by a 1.0V rail.

There is a differential 100MHz signal provided to the SoC FPGA related to the IP needs.

| Signal Name | FPGA Ball | Signal Type |
| --- | --- | --- |
| PCIE_100M_CK_P | AY120 | Clock Generator(1.8V) |
| PCIE_100M_CK_N | AY115 | Clock Generator (1.8V) |

J1 Edge Connector:

| Signal Name | FPGA Ball | Signal Type |
| --- | --- | --- |
| PCIE_RSTb | CF132 | GPIO (3.3V) |
| PCIE_R_WAKE | D34 | GPIO (3.3V) |
| PCIE_CLK_P | AV120 | J1 |
| PCIE_CLK_N | AV115 | J1 |
| PET0_P | GTSL1B_RX_CH0P (BD135) | J1 |
| PET0_N | GTSL1B_RX_CH0N (BD133) | J1 |
| PET1_P | GTSL1B_RX_CH1P (BB135) | J1 |
| PET1_N | GTSL1B_RX_CH1N (BB133) | J1 |
| PET2_P | GTSL1B_RX_CH2N (AY135)* | J1 |
| PET2_N | GTSL1B_RX_CH2P (AY133)* | J1 |
| PET3_P | GTSL1B_RX_CH3P (AV135) | J1 |
| PET3_N | GTSL1B_RX_CH3N (AV133) | J1 |
| PER0_P | GTSL1B_TX_CH0P (BE129) | J1 |
| PER0_N | GTSL1B_TX_CH0N (BE126) | J1 |
| PER1_P | GTSL1B_TX_CH1P (BC129) | J1 |
| PER1_N | GTSL1B_TX_CH1N (BC126) | J1 |
| PER2_P | GTSL1B_TX_CH2P (BA129) | J1 |
| PER2_N | GTSL1B_TX_CH2N (BA126) | J1 |
| PER3_P | GTSL1B_TX_CH3P (AW129) | J1 |
| PER3_N | GTSL1B_TX_CH3N (AW126) | J1 |

\* Must be assigned this way for Quartus to pass. The PCIe takes care of the reversal
<br>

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

The USB-C connector (J5) provides two UART COM ports into the FPGA fabric and HPS via the FTDI UB3 Blaster.
These pins are connected to a 1.8V bank.

| Signal Name | FPGA Ball | Function |
| --- | --- | --- |
| DBG_TXD | G2 | FPGA UART TXD |
| DBG_RXD | J2 | FPGA UART RXD |
| UART0_TXD | W134 | HPS UART TXD |
| UART0_RXD | AK115 | HPS UART RXD |

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/GoldenEagle/uart_j5.png" width="300" hspace="10" />

<br>

## PMOD Connector (J17)


| Signal Name | FPGA Ball | VCCIO |
| --- | --- | --- |
| P0_IO1 | BE115 | 3.3V |
| P0_IO2 | BF111 | 3.3V |
| P0_IO3 | BF107 | 3.3V |
| P0_IO4 | BE107 | 3.3V |
| P0_IO5 | BF120 | 3.3V |
| P0_IO6 | BE111 | 3.3V |
| P0_IO7 | BF115 | 3.3V |
| P0_IO8 | BH118 | 3.3V |

<br>

## MIPI CSI-2

The GoldenEagle board has 2 22-pin MIPI CSI-2 connectors (J14 and J16) for MIPI cameras.

### CSI0 (J14)
J8 is ZIF FPC connector with 0.5mm pitch. Its pin assignment is listed below:
The I2C pins CSI0_SCL/CSI0_SDA are driven from channel 2 of the I2C MUX (U15).

| Signal Name | FPGA Ball | IO Voltage |
| --- | :---: | -- |
| CSI0_GPIO0 | A17 | 3.3V |
| CSI0_GPIO1 | BU109 | 3.3V |
| MUX I2C_SCL | D4 | 1.8V |
| MUX I2C_SDA | F4 | 1.8V |
| CSI0_REFCK* | BM71 | 1.1V |
| CSI0_C_P | BF86 | 1.1V |
| CSI0_C_N | BE86 | 1.1V |
| CSI0_D0_P | BE96 | 1.1V |
| CSI0_D0_N | BE93 | 1.1V |
| CSI0_D1_P | BF93 | 1.1V |
| CSI0_D1_N | BF90 | 1.1V |
| CSI0_D2_P | BE83 | 1.1V |
| CSI0_D2_N | BF83 | 1.1V |
| CSI0_D3_P | BE79 | 1.1V |
| CSI0_D3_N | BE75 | 1.1V |

\* DPHY 25MHz REFCLK (MIPI0_REFCK) from Si5332


<br>

### CSI1 (J16)
J16 is ZIF FPC connector with 0.5mm pitch. Its pin assignment is listed below:
The I2C pins CSI1_SCL/CSI1_SDA are driven from channel 3 of the I2C MUX (U15).

| Signal Name | FPGA Ball | IO Voltage |
| --- | :---: | -- |
| CSI1_GPIO0 | A20| 3.3V |
| CSI1_GPIO1 | BF104| 3.3V |
| MUX I2C_SCL | D4 | 1.8V |
| MUX I2C_SDA | F4 | 1.8V |
| CSI1_REFCK* | V98 | 1.1V |
| CSI1_C_P | AG90 | 1.1V |
| CSI1_C_N | AG93 | 1.1V |
| CSI1_D0_P | AG100 | 1.1V |
| CSI1_D0_N | AG104 | 1.1V |
| CSI1_D1_P | AC100 | 1.1V |
| CSI1_D1_N | AC96 | 1.1V |
| CSI1_D2_P | AC90 | 1.1V |
| CSI1_D2_N | AC86 | 1.1V |
| CSI1_D3_P | Y98 | 1.1V |
| CSI1_D3_N | Y95 | 1.1V |

\* DPHY 25MHz REFCLK (MIPI1_REFCK) from Si5332

<br>

## CRUVI LS C (J20)
The CRUVI LS C (J20) is a dual-row 2mm pitch connector. it is connected to HVIO pins driven at 3.3V.
| Signal Name | FPGA Ball | CRUVI LS Pin |
| --- | :---: | :---: |
| C0 | BK109 | 3 |
| C1 | BR109 | 5 |
| C2 | BM118 | 7  |
| C3 | BK118 | 9 |
| C4 | BP112 | 4 |
| C5 | BH109 | 8 |
| C6 | BM112 | 1 |
| C7 | BK112 | 2 |

## CRUVI HS
There are 2 CRUVI HS connectors (J21 (X), J19 (Y)) on the GoldenEagle board.
They are connected to HSIO pins to provide differential signaling.
In addition to differential pair signals, CRUVI HS connectors have single-ended signals driven from 3.3V HVIO pin.

### HS_X (J21)

| Signal Name | FPGA Ball | CRUVI HS J21 | IO Voltage |
| --- | :---: | :---: | --- |
| CX_REFCLK| BM109 | 11 | 3.3V |
| CX_SMB_ALERT| BR112 | 3 | 3.3V |
| CX_SMB_SCL | A11 | 7 | 3.3V |
| CX_SMB_SDA| B11 | 5 | 3.3V |
| CX_B5_P | P44 | 45 | VIO_CRUVI_T* |
| CX_B5_N | T44 | 47 | VIO_CRUVI_T* |
| CX_B4_P | V58 | 39 | VIO_CRUVI_T* |
| CX_B4_N | T58 | 41 | VIO_CRUVI_T* |
| CX_B3_P | P55 | 33 | VIO_CRUVI_T* |
| CX_B3_N | T55 | 35 | VIO_CRUVI_T* |
| CX_B2_P | K55 | 27 | VIO_CRUVI_T* |
| CX_B2_N | M55 | 29 | VIO_CRUVI_T* |
| CX_A4_P | V47 | 38 | VIO_CRUVI_T* |
| CX_A4_N | T47 | 40 | VIO_CRUVI_T* |
| CX_B0_P | F55 | 15 | VIO_CRUVI_T* |
| CX_B0_N | D55 | 17 | VIO_CRUVI_T* |
| CX_B1_P | M58 | 21 | VIO_CRUVI_T** |
| CX_B1_N | K58 | 23 | VIO_CRUVI_T* |
| CX_A0_P | D44 | 14 | VIO_CRUVI_T* |
| CX_A0_N | F44 | 16 | VIO_CRUVI_T* |
| CX_A1_P | H58 | 20 | VIO_CRUVI_T* |
| CX_A1_N | F58 | 22 | VIO_CRUVI_T* |
| CX_A2_P | F47 | 26 | VIO_CRUVI_T* |
| CX_A2_N | H47 | 28 | VIO_CRUVI_T* |
| CX_A3_P | M47 | 32 | VIO_CRUVI_T* |
| CX_A3_N | K47 | 34 | VIO_CRUVI_T* |
| CX_A5_P | K44 | 44 | VIO_CRUVI_T* |
| CX_A5_N | M44 | 46 | VIO_CRUVI_T* |
| CX_HSIO | B45 | 2 | VIO_CRUVI_T* |
| CX_HSO | A48 | 6 | VIO_CRUVI_T* |
| CX_HSI | A63 | 10 | VIO_CRUVI_T* |
| CX_RESET | A51 | 8 | VIO_CRUVI_T* |

\* VIO_CRUVI_T Voltage : 1.2V/1.3V depending on CRUVI_VADJ_T setting of S10B (pin2-7) . S10B OFF = 1.2V, S10B ON = 1.3V

### HS_YZ

| Signal Name | FPGA Ball | CRUVI HS J19 | IO Voltage |
| --- | :---: | :---: | --- |
| CY_REFCLK| CL125 | 11 | 3.3V |
| CY_SMB_ALERT| CG134 | 3 | 3.3V |
| CY_SMB_SCL | CD134 | 7 | 3.3V |
| CY_SMB_SDA | CD135 | 5 | 3.3V |
| CY_B5_P | H67 | 45 | VIO_CRUVI_B * |
| CY_B5_N | F67 | 47 | VIO_CRUVI_B * |
| CY_B4_P | F77 | 39 | VIO_CRUVI_B * |
| CY_B4_N | H77 | 41 | VIO_CRUVI_B * |
| CY_B3_P | K77 | 33 | VIO_CRUVI_B * |
| CY_B3_N | M77 | 35 | VIO_CRUVI_B * |
| CY_B2_P | D74 | 27 | VIO_CRUVI_B * |
| CY_B2_N | F74 | 29 | VIO_CRUVI_B * |
| CY_A4_P | M67 | 38 | VIO_CRUVI_B * |
| CY_A4_N | K67 | 40 | VIO_CRUVI_B * |
| CY_B0_P | M74 | 15 | VIO_CRUVI_B * |
| CY_B0_N | K74 | 17 | VIO_CRUVI_B * |
| CY_B1_P | V77| 21 | VIO_CRUVI_B * |
| CY_B1_N | T77 | 23 | VIO_CRUVI_B * |
| CY_A0_P | T65 | 14 | VIO_CRUVI_B * |
| CY_A0_N | P65 | 16 | VIO_CRUVI_B * |
| CY_A1_P | P74 | 20 | VIO_CRUVI_B * |
| CY_A1_N | T74 | 22 | VIO_CRUVI_B * |
| CY_A2_P | M65 | 26 | VIO_CRUVI_B * |
| CY_A2_N | K65 | 28 | VIO_CRUVI_B * |
| CY_A3_P | V67 | 32 | VIO_CRUVI_B * |
| CY_A3_N | T67 | 34 | VIO_CRUVI_B * |
| CY_A5_P | F65 | 44 | VIO_CRUVI_B * |
| CY_A5_N | D65 | 46 | VIO_CRUVI_B * |
| CY_HSIO | A70 | 2 | VIO_CRUVI_B * |
| CY_HSO | B70 | 6 | VIO_CRUVI_B * |
| CY_HSI | A82 | 10 | VIO_CRUVI_B * |
| CY_RESET | B82 | 8 | VIO_CRUVI_B * |

\* VIO_CRUVI_B Voltage : 1.2V/1.3V depending on CRUVI_VADJ_B setting of S10A (pin1-8) . S10A OFF = 1.2V, S10A ON = 1.3V

<br>

### CRUVI_GTX 

CRUVI GTX is the Gigabit-speed version of the CRUVI ecosystem that provides a connection surface for peripheral modules using Gigabit Transceivers.

|Board Reference | FPGA Pin No. | Conn. Pin No. | Pin Func. | Description | I/O Std
| --- | --- | --- | --- | --- | --- |
|GTSR4A_TX0_N | PIN_BY10 | A2 | Output | GTSR4A Transceiver TX0_N | CML
|GTSR4A_TX0_P | PIN_BY7 | A3 | Output | GTSR4A Transceiver TX0_N | CML
|GTSR4A_TX1_N | PIN_BT10 | A5 | Output | GTSR4A Transceiver TX0_N | CML
|GTSR4A_TX1_P | PIN_BT7 | A6 | Output | GTSR4A Transceiver TX0_N | CML
|GTSR4A_TX2_N | PIN_BL10 | A8 | Output | GTSR4A Transceiver TX0_N | CML
|GTSR4A_TX2_P | PIN_BL7 | A9 | Output | GTSR4A Transceiver TX0_N | CML
|GTSR4A_TX3_N | PIN_BG10 | A11 | Output | GTSR4A Transceiver TX0_N | CML
|GTSR4A_TX3_P | PIN_BG7 | A12 | Output | GTSR4A Transceiver TX0_N | CML
|GTSR4A_RX0_N | PIN_CB3 | D2 | Input | GTSR4A Transceiver RX0_N | CML
|GTSR4A_RX0_P | PIN_CB1 | D3 | Bidir | GTSR4A Transceiver RX0_P | CML
|GTSR4A_RX1_N | PIN_BV3 | D5 | Bidir | GTSR4A Transceiver RX0_N | CML
|GTSR4A_RX1_P | PIN_BV1 | D6 | Bidir | GTSR4A Transceiver RX0_P | CML
|GTSR4A_RX2_N | PIN_BN3 | D8 | Bidir | GTSR4A Transceiver RX0_N | CML
|GTSR4A_RX2_P | PIN_BN1 | D9 | Bidir | GTSR4A Transceiver RX0_P | CML
|GTSR4A_RX3_N | PIN_BJ3 | D11 | Bidir | GTSR4A Transceiver RX0_N | CML
|GTSR4A_RX3_P | PIN_BJ1 | D12 | Bidir | GTSR4A Transceiver RX0_P | CML
|GBTCLK0_N | PIN_BB21 | D14 | Input | GTSR4A Clock_N | CML
|GBTCLK0_P | PIN_BB16 | D15 | Input | GTSR4A Clock_P | CML
|LS_IO1 | PIN_BK22 | A17 | Bidir | GPIO | 3.3-V LVCMOS
|LS_IO2 | PIN_BU19 | A18 | Bidir | GPIO | 3.3-V LVCMOS
|LS_IO3 | PIN_BM19 | A19 | Bidir | GPIO | 3.3-V LVCMOS
|LS_IO4 | PIN_BR19 | A20 | Bidir | GPIO | 3.3-V LVCMOS
|LS_IO5 | PIN_CK2 | D17 | - | GPIO | 3.3-V LVCMOS
|LS_IO6 | PIN_CJ2 | D18 | - | GPIO | 3.3-V LVCMOS
|LS_IO7 | PIN_CK4 | D19 | - | GPIO | 3.3-V LVCMOS
|LS_IO8 | PIN_CH4 | D20 | - | GPIO | 3.3-V LVCMOS
|LS_SCL | PIN_BF25 | B19 | - | I2C Clock Signal | 3.3-V LVCMOS
|LS_SDA | PIN_BF16 | B20 | - | I2C Data SIgnal | 3.3-V LVCMOS
|HS_D0_N | - | B1 | - | Unused | -
|HS_D0_P | - | B2 | - | Unused | -
|HS_D1_N | - | B4 | - | Unused | -
|HS_D1_P | - | B5 | - | Unused | -
|HS_D2_N | - | B7 | - | Unused | -
|HS_D2_P | - | B8 | - | Unused | -
|HS_D3_N | - | B10 | - | Unused | -
|HS_D3_P | - | B11 | - | Unused | -
|HS_D4_N | - | B13 | - | Unused | -
|HS_D4_P | - | B14 | - | Unused | -
|HS_D5_N | Y47 | B16 | Bidir | Clock-Capable Differential Signal | Adjustable**
|HS_D5_P | Y44 | B17 | Bidir | Clock-Capable Differential Signal | Adjustable**
|HS_D6_N | - | C1 | - | Unused | -
|HS_D6_P | - | C2 | - | Unused | -
|HS_D7_N | - | C4 | - | Unused | -
|HS_D7_P | - | C5 | - | Unused | -
|HS_D8_N | - | C7 | - | Unused | -
|HS_D8_P | - | C8 | - | Unused | -
|HS_D9_N | - | C10 | - | Unused | -
|HS_D9_P | - | C11 | - | Unused | -
|HS_D10_N | - | C13 | - | Unused | -
|HS_D10_P | - | C14 | - | Unused | -
|HS_D11_N | AG53 | C16 | Bidir | Differential Signal | Adjustable**
|HS_D11_P | AG57 | C17 | Bidir | Differential Signal | Adjustable**

\*\* “1.2V True Differential Signaling” or “1.3V True Differential Signaling”. Depending on VIO_CRUVI_T

<br>

### nVME

The development kit supports a single NVME interface via a Key M socket.

| Board Reference | FPGA Pin No. | Pin Func. | Description | I/O Std|
| --- | --- | --- | --- | --- |
| GTSL1C_TX0_P | PIN_AU129 | Output | Transmitter data | High Speed Differential I/O|
| GTSL1C_TX0_N | PIN_AU126 | Output | Transmitter data | High Speed Differential I/O|
| GTSL1C_RX0_P | PIN_AT135 | Input | Receiver data | High Speed Differential I/O|
| GTSL1C_RX0_N | PIN_AT133 | Input | Receiver data | High Speed Differential I/O|
| SSD_RCLK_P | - | - | 100MHz from Si5332A (U10) | LVDS 1.8V|
| SSD_RCLK_N | - | - | 100MHz from Si5332A (U10) | LVDS 1.8V|
| SSD1_PERSTn | PIN_CF128 | Input | PCIe Reset | 3.3-V LVCMOS|
| SSD1_CLKRQ | PIN_A14 | Input | Clock Request | 3.3-V LVCMOS|
| SSD1_WAKE | PIN_B14 | Output | Wake from low-power state | 3.3-V LVCMOS|

<br>

***

**[Return - Developer Documentation](https://github.com/ArrowElectronics/Agilex-5/wiki/Agilex-5-E-Series-AXE5-GoldenEagle-Development-Platform#developer-documentation)**\
**[Return - AXE5-GoldenEagle Development Platform](https://github.com/ArrowElectronics/Agilex-5/wiki/Agilex-5-E-Series-AXE5-GoldenEagle-Development-Platform)**  

[Intel Agilex 5 E_series SoC]: <https://www.intel.com/content/www/us/en/products/docs/programmable/agilex-5-e-series-fpga.html>



