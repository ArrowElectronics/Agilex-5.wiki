# AXE5-Eagle Connector Pin Assignments

## FMC+ Connector
The FMC+ is a High Serial Pin Connector (HSPC) with 560 pins arranged in a 14x40 array.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/promo3/FMC+.png" width="900" hspace="10" />

### FMC+ (J3) Pinout
| FMC+ Pin | FPGA Ball |Signal Name | | FMC+ Pin | FPGA Ball | Signal Name |
| --- | --- | --- | --- | --- | --- | --- |
| A1 | | GND | | B1 | | CLK_DIR |
| A2 | GTSR4C_RX_CH1P(AT1) | DP1_M2C_P | | B2 | | GND |
| A3 | GTSR4C_RX_CH1N(AT3) | DP1_M2C_N | | B3 | | GND |
| A4 | | GND | | B4 | | DP9_M2C_P |
| A5 | | GND | | B5 | | DP9_M2C_N |
| A6 | GTSR4C_RX_CH2P(AP1)| DP2_M2C_P | | B6 | | GND |
| A7 | GTSR4C_RX_CH2N(AP3)| DP2_M2C_N | | B7 | | GND |
| A8 | | GND | | B8 | | DP9_M2C_P |
| A9 | | GND | | B9 | | DP9_M2C_N |
| A10 | GTSR4C_RX_CH3P(AM1)| DP3_M2C_P| | B10 | | GND |
| A11 | GTSR4C_RX_CH3N(AM3)| DP3_M2C_N| | B11| | GND |
| A12 | | GND | | B12 | GTSR4B_RX_CH3P(AY1) | DP7_M2C_P|
| A13 | | GND | | B13 | GTSR4B_RX_CH3N(AY3) | DP7_M2C_N|
| A14 | GTSR4B_RX_CH0P(BF1)| DP4_M2C_P| | B14 | | GND |
| A15 | GTSR4B_RX_CH0N(BF3)| DP4_M2C_N| | B15 | | GND |
| A16 | | GND | | B16 | GTSR4B_RX_CH2P(BB1) | DP6_M2C_P |
| A17 | | GND | | B17 | GTSR4B_RX_CH2N(BB3)| DP6_M2C_N |
| A18 | GTSR4B_RX_CH1P(BD1)| DP5_M2C_P| | B18| | GND |
| A19 | GTSR4B_RX_CH1N(BD3)| DP5_M2C_N| | B19 | | GND |
| A20 | | GND | | B20 | | GBTCLK1_M2C_P |
| A21 | | GND | | B21 | | GBTCLK1_M2C_N |
| A22 | GTSR4C_TX_CH1P(AR7) | DP1_C2M_P| | B22 | | GND |
| A23 | GTSR4C_TX_CH1N(AR10) | DP1_C2M_N| | B23 | | GND |
| A24 | | GND | | B24 | | DP9_C2M_P |
| A25 | | GND | | B25 | | DP9_C2M_N |
| A26 | GTSR4C_TX_CH2P(AN7) | DP2_C2M_P| | | | GND |
| A27 | GTSR4C_TX_CH2N(AN10) | DP2_C2M_N| | | | GND |
| A28 | | GND | | B28 | | DP8_C2M_P|
| A29 | | GND | | B29 | | DP8_C2M_N |
| A30 | GTSR4C_TX_CH3P(AL7) | DP3_C2M_P| | B30 | | GND |
| A31 | GTSR4C_TX_CH3N(AL10) | DP3_C2M_N| | B31 | | GND |
| A32 | | GND | | B32 | GTSR4B_TX_CH3P(AW7) | DP7_C2M_P |
| A33 | | GND | | B33 | GTSR4B_TX_CH3N(AW10) | DP7_C2M_N |
| A34 | GTSR4B_TX_CH0P(BE7) | DP4_C2M_P | | B34 | | GND |
| A35 | GTSR4B_TX_CH0N(BE10) | DP4_C2M_N | | B35 | | GND |
| A36 | | GND | | B36 | GTSR4B_TX_CH2P(BA7) | DP6_C2M_P |
| A37 | | GND | | B37 | GTSR4B_TX_CH2N(BA10) | DP6_C2M_N |
| A38 | GTSR4B_TX_CH1P(BC7) | DP5_C2M_P| | B38 | | GND |
| A39 | GTSR4B_TX_CH1P(BV10) | DP5_C2M_N | | B39 | | GND |
| A40 | | GND | | B40 | | RES0 |


| FMC+ Pin | FPGA Ball |Signal Name | | FMC+ Pin | FPGA Ball | Signal Name |
| --- | --- | --- | --- | --- | --- | --- |
| C1 | | GND | | D1 | | PG_C2M |
| C2 | GTSR4C_TX_CH0P(AU7) | DP0_C2M_P | | D2 | | GND |
| C3 | GTSR4C_TX_CH0N(AU10) | DP0_C2M_N | | D3 | | GND |
| C4 | | GND | | D4 | | GBTCLK0_M2C_P |
| C5 | | GND | | D5 | | GBTCLK0_M2C_N |
| C6 | GTSR4C_RX_CH0P(AV1) | DP0_M2C_P | | D6 | | GND |
| C7 | GTSR4C_RX_CH0N(AV3) | DP0_M2C_N | | D7 | | GND |
| C8 | | GND | | D8 | CF22 | LA01_CC_P |
| C9 | | GND | | D9 | CH22 | LA01_CC_N |
| C10 | CK8 | LA06_P | | D10 | | GND |
| C11 | CL6 | LA06_N | | D11| CH31| LA05_P |
| C12 | | GND | | D12 | CF31| LA05_N |
| C13 | | GND | | D13 | | GND |
| C14 | CL20 | LA10_P | | D14 | CK17| LA09_P |
| C15 | CK20 | LA10_N | | D15 | CL17| LA09_N |
| C16 | | GND | | D16 | | GND |
| C17 | | GND | | D17 | | LA13_P |
| C18 | BF57 | LA14_P | | D18 | | LA13_N |
| C19 | BF53 | LA14_N | | D19 | | GND |
| C20 | | GND | | D20 | BF68 | LA17_CC_P |
| C21 | | GND | | D21 | BE68 | LA17_CC_N |
| C22 | BK38 | LA18_CC_P | | D22 | | GND |
| C23 | BM38 | LA18_CC_N | | D23 | BR52| LA23_P |
| C24 | | GND | | D24 | BU52 | LA23_N |
| C25 | | GND | | D25	 | | GND |
| C26 | CH41 | LA27_P | | D26 | CC41 | LA26_P |
| C27 | CF41 | LA27_N | | D27 | CA41 | LA26_N |
| C28 | | GND | | D28 | | GND |
| C29 | | GND | | D29 | | FMC_TCK |
| C30 | | FMC_SCL | | D30 | | FMC_TDI |
| C31 | | FMC_SDA | | D31 | | FMC_TDO |
| C32 | | GND | | D32 | | 3.3V_AUX |
| C33 | | GND | | D33 | | FMC_TMS |
| C34 | | GND | | D34 | | FMC_TRST_L |
| C35 | | 12P0V | | D35 | | GND |
| C36 | | GND | | D36 | | 3P3V |
| C37 | | 12P0V | | D37 | | GND |
| C38 | | GND | | D38 | | 3P3V |
| C39 | | 3P3V | | D39 | | GND |
| C40 | | GND | | D40 | | 3P3V |

| FMC+ Pin | FPGA Ball |Signal Name | | FMC+ Pin | FPGA Ball | Signal Name |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | | GND | | F1 | | PG_M2C |
| E2 | | HA01_CC_P | | F2 | | GND |
| E3 | | HA01_CC_N | | F3 | | GND |
| E4 | | GND | | F4 | | HA00_CC_P |
| E5 | | GND | | F5 | | HA00_CC_N |
| E6 | | HA05_P | | F6 | | GND |
| E7 | | HA05_N | | F7 | | HA04_P |
| E8 | | GND | | F8 | | HA04_N |
| E9 | | HA09_P | | F9 | | GND |
| E10 | | HA09_N | | F10 | | HA08_P |
| E11 | | GND | | F11 | | HA08_N |
| E12 | | HA13_P | | F12 | | GND |
| E13 | | HA13_N | | F13 | | HA12_P |
| E14 | | GND | | F14 | | HA12_N |
| E15 | | HA16_P | | F15 | | GND |
| E16 | | HA16_N | | F16 | | HA15_P |
| E17 | | GND | | F17 | | HA15_N |
| E18 | | HA20_P | | F18 | | GND |
| E19 | | HA20_N | | F19 | | HA19_P |
| E20 | | GND | | F20 | | HA19_N |
| E21 | | HB03_P | | F21 | | GND |
| E22 | | HB03_N | | F22 | | HB02_P |
| E23 | | GND | | F23 | | HB02_N |
| E24 | | HB05_P | | F24 | | GND |
| E25 | | HB05_N | | F25 | | HB04_P |
| E26 | | GND | | F26 | | HB04_N |
| E27 | | HHB09_P | | F27 | | GND |
| E28 | | HB09_N | | F28 | | HB08_P |
| E29 | | GND | | F29 | | HB08_N |
| E30 | | HB13_P | | F30 | | GND |
| E31 | | HB13_N | | F31 | | HB12_P |
| E32 | | GND | | F32 | | HB12_N |
| E33 | | HB19_P | | F33 | | GND |
| E34 | | HB19_N | | F34 | | HB16_P |
| E35 | | GND | | F35 | | HB16_N |
| E36 | | HB21_P | | F36 | | GND |
| E37 | | HB21_N | | F37 | | HB20_P |
| E38 | | GND | | F38 | | HB20_N |
| E39 | | VADJ | | F39 | | GND |
| E40 | | GND | | F40 | | VADJ |

| FMC+ Pin | FPGA Ball |Signal Name | | FMC+ Pin | FPGA Ball | Signal Name |
| --- | --- | --- | --- | --- | --- | --- |
| G1 | | GND | | H1 | | VREF_A_M2C |
| G2 | | CLK1_M2C_P | | H2 | | PRSNT_M2C_L |
| G3 | | CLK1_M2C_N | | H3 | | GND |
| G4 | | GND | | H4 | | CLK0_M2C_P |
| G5 | | GND | | H5 | | CLK0_M2C_N |
| G6 | CF19 | LA00_CC_P | | H6 | | GND |
| G7 | CC19| LA00_CC_N | | H7 | CC22 | LA02_P |
| G8 | | GND | | H8 | CA22 | LA02_N |
| G9 | CF28 | LA03_P | | H9 | | GND |
| G10 | CC28 | LA03_N | | H10 | CA31 | LA04_P |
| G11 | | GND | | H11 | CC31 | LA04_N |
| G12 | CL14 | LA08_P | | H12 | | GND |
| G13 | CL11 | LA08_N | | H13 | CK11 | LA07_P |
| G14 | | GND | | H14 | CL8 | LA07_N |
| G15 | BE46 | LA12_P | | H15 | | GND |
| G16 | BF46 | LA12_N | | H16 | CL23 | LA11_P |
| G17 | | GND | | H17 | CK26 | LA11_N |
| G18 | BE64 | LA16_P | | H18 | | GND |
| G19 | BF64 | LA16_N | | H19 | BE61 | LA15_P |
| G20 | | GND | | H20 | BE57 | LA15_N |
| G21 | BR38 | LA20_P | | H21 | | GND |
| G22 | BU38 | LA20_N | | H22 | CA38 | LA19_P |
| G23 | | GND | | H23 | BW38 | LA19_N |
| G24 | BW49| LA22_P | | H24 | | GND |
| G25 | CA49 | LA22_N | | H25 | BR41 | LA21_P |
| G26 | | GND | | H26 | BU41 | LA21_N |
| G27 | CH38 | LA25_P | | H27 | | GND |
| G28 | CF38 | LA25_N | | H28 | BR49 | LA24_P |
| G29 | | GND | | H29 | BU49 | LA24_N |
| G30 | CC52 | LA29_P | | H30 | | GND |
| G31 | CA52 | LA29_N | | H31 | CF49 | LA28_P |
| G32 | | GND | | H32 | CH49 | LA28_N |
| G33 | CK30 | LA31_P | | H33 | | GND |
| G34 | CL26| LA31_N | | H34 | CF52| LA30_P |
| G35 | | GND | | H35 | CH52 | LA30_N |
| G36 | CK35 | LA33_P | | H36 | | GND |
| G37 | CL35 | LA33_N | | H37 | CK33 | LA32_P |
| G38 | | GND | | H38 | CL30 | LA32_N |
| G39 | | VADJ | | H39 | | GND |
| G40 | | GND | | H40 | | VADJ |

| FMC+ Pin | FPGA Ball |Signal Name | | FMC+ Pin | FPGA Ball | Signal Name |
| --- | --- | --- | --- | --- | --- | --- |
| J1 | | GND | | K1 | | VREF_B_M2C |
| J2 | | CLK3_BIDIR_P | | K2 | | GND|
| J3 | | CLK3_BIDIR_N | | K3 | | GND |
| J4 | | GND | | K4 | | CLK2_BIDIR_P |
| J5 | | GND | | K5 | | CLK2_BIDIR_N |
| J6 | | HA03_P | | K6 | | GND |
| J7 | | HA03_N | | K7 | | HA02_P |
| J8 | | GND | | K8 | | HA02_N |
| J9 | | HA07_P | | K9 | | GND |
| J10 | | HA07_N | | K10 | | HA06_P |
| J11 | | GND | | K11 | | HA06_N |
| J12 | | HA11_P | | K12 | | GND |
| J13 | | HA11_N | | K13 | | HA10_P |
| J14 | | GND | | K14 | | HA10_N |
| J15 | | HA14_P | | K15 | | GND |
| J16 | | HA14_N | | K16 | | HA17_CC_P |
| J17 | | GND | | K17 | | HA17_CC_N |
| J18 | | HA18_P | | K18 | | GND |
| J19 | | HA18_N | | K19 | | HA21_P |
| J20 | | GND | | K20 | | HA21_N |
| J21 | | HA22_P | | K21 | | GND |
| J22 | | HA22_N | | K22 | | HA23_P |
| J23 | | GND | | K23 | | HA23_N |
| J24 | | HB01_P | | K24 | | GND |
| J25 | | HB01_N | | K25 | | HB00_CC_P |
| J26 | | GND | | K26 | | Hb00_CC_N |
| J27 | | HB07_P | | K27 | | GND |
| J28 | | HB07_N | | K28 | | HB06_CC_P |
| J29 | | GND | | K29 | | HB06_CC_N |
| J30 | | HB11_P | | K30 | | GND |
| J31 | | HB11_N | | K31 | | HB10_P |
| J32 | | GND | | K32 | | HB10_N |
| J33 | | HB15_P | | K33 | | GND |
| J34 | | HB15_N | | K34 | | HB14_P |
| J35 | | GND | | K35 | | HB14_N |
| J36 | | HB18_P | | K36 | | GND |
| J37 | | HB18_N | | K37 | | HB17_CC_P |
| J38 | | GND | | K38 | | HB17_CC_N |
| J39 | | VIO_B_M2C| | K39 | | GND |
| J40 | | GND| | K40 | | VIO_B_M2C |



| FMC+ Pin | FPGA Ball |Signal Name | | FMC+ Pin | FPGA Ball | Signal Name |
| --- | --- | --- | --- | --- | --- | --- |
| L1 | | RES1 | | M1 | | GND |
| L2 | | GND | | M2 | | DP23_M2C_P |
| L3 | | GND | | M3 | | DP23_M2C_n |
| L4 | | BGTCLK4_M2C_P | | M4 | | GND |
| L5 | | BGTCLK4_M2C_N | | M5 | | GND |
| L6 | | GND | | M6 | | DP22_M2C_P |
| L7 | | GND | | M7 | | DP22_M2C_n |
| L8 | | BGTCLK3_M2C_P | | M8 | | GND |
| L9 | | BGTCLK3_M2C_N | | M9 | | GND |
| L10 | | GND | | M10 | | DP21_M2C_P |
| L11 | | GND | | M11 | | DP21_M2C_n |
| L12 | | BGTCLK2_M2C_P | | M12 | | GND |
| L13 | | BGTCLK2_M2C_N | | M13 | | GND |
| L14 | | GND | | M14 | | DP20_M2C_P |
| L15 | | GND | | M15 | | DP20_M2C_n |
| L16 | | SYNC_C2M_P | | M16 | | GND |
| L17 | | SYNC_C2M_N | | M17 | | GND |
| L18 | | GND | | M18 | | DP14_C2M_P |
| L19 | | GND | | M19 | | DP23_M2C_n |
| L20 | | REFCLK_C2M_P | | M20 | | GND |
| L21 | | REFCLK_C2M_N | | M21 | | GND |
| L22 | | GND | | M22 | | DP15_C2M_P |
| L23 | | GND | | M23 | | DP15_C2M_n |
| L24 | | REFCLK_M2C_P | | M24 | | GND |
| L25 | | REFCLK_M2C_N | | M25 | | GND |
| L26 | | GND | | M26 | | DP16_C2M_P |
| L27 | | GND | | M27 | | DP16_C2M_n |
| L28 | | SYNC_M2C_P | | M28 | | GND |
| L29 | | SYNC_M2C_N | | M29 | | GND |
| L30 | | GND | | M30 | | DP17_C2M_P |
| L31 | | GND | | M31 | | DP17_C2M_n |
| L32 | | RES2 | | M32 | | GND |
| L33 | | RES3 | | M33 | | GND |
| L34 | | GND | | M34 | | DP18_C2M_P |
| L35 | | GND | | M35 | | DP18_C2M_n |
| L36 | | 12P0V | | M36 | | GND |
| L37 | | 12.0V | | M37 | | GND |
| L38 | | GND | | M38 | | DP19_C2M_P |
| L39 | | GND | | M39 | | DP19_C2M_n |
| L40 | | 12P0V | | M40 | | GND |

| FMC+ Pin | FPGA Ball |Signal Name | | FMC+ Pin | FPGA Ball | Signal Name |
| --- | --- | --- | --- | --- | --- | --- |
| Z1 | | HSPC_PRSNT_M2C_L | | Y1 | | GND |
| Z2 | | GND | | Y2 | | DP23_C2M_P |
| Z3 | | GND | | Y3 | | DP23_C2M_N |
| Z4 | | DP22_C2M_P| | Y4 | | GND |
| Z5 | | DP22_C2M_P| | Y5 | | GND |
| Z6 | | GND | | Y6 | | DP21_C2M_P |
| Z7 | | GND | | Y7 | | DP21_C2M_N |
| Z8 | | DP20_C2M_P| | Y8 | | GND |
| Z9 | | DP20_C2M_P| | Y9 | | GND |
| Z10 | | GND | | Y10 | | DP10_M2C_P |
| Z11 | | GND | | Y11 | | DP10_M2C_N |
| Z12 | | DP11_M2C_P | | Y12 | | GND |
| Z13 | | DP11_M2C_N | | Y13 | | GND |
| Z14 | | GND | | Y14 | | DP12_M2C_P |
| Z15 | | GND | | Y15 | | DP12_M2C_N |
| Z16 | | DP13_M2C_P | | Y16 | | GND |
| Z17 | | DP13_M2C_N | | Y17 | | GND |
| Z18 | | GND | | Y18 | | DP14_M2C_P |
| Z19 | | GND | | Y19 | | DP14_M2C_N | 
| Z20 | | GBTCLK5_M2C_P | | Y20 | | GND |
| Z21 | | GBTCLK5_M2C_N | | Y921 | | GND |
| Z22 | | GND | | Y22 | | DP15_M2C_P |
| Z23 | | GND | | Y23 | | DP15_M2C_N |
| Z24 | | DP10_C2M_P| | Y24 | | GND |
| Z25 | | DP10_C2M_P| | Y25 | | GND |
| Z26 | | GND | | Y26 | | DP11_C2M_P |
| Z27 | | GND | | Y27 | | DP11_C2M_N |
| Z28 | | DP12_C2M_P| | Y28 | | GND |
| Z29 | | DP12_C2M_P| | Y29 | | GND |
| Z30 | | GND | | Y30 | | DP13_C2M_P |
| Z31 | | GND | | Y31 | | DP13_C2M_N |
| Z32 | | DP16_M2C_P | | Y32 | | GND |
| Z33 | | DP16_M2C_N | | Y33 | | GND |
| Z34 | | GND | | Y34 | | DP17_M2C_P |
| Z35 | | GND | | Y35 | | DP17_M2C_N |
| Z36 | | DP18_M2C_P | | Y16 | | GND |
| Z37 | | DP18_M2C_N | | Y37 | | GND |
| Z38 | | GND | | Y38 | | DP19_M2C_P |
| Z39 | | GND | | Y39 | | DP19_M2C_N |
| Z40 | | 3P3V| | Y40 | | GND |

<br>

## SFP+ Connector

<br>

## HDMI Connector

<br>

## RJ-45 Connector

<br>

## SD Card Connector


<br>

## PCIe

<br>

## USB Type-A

<br>

## Micro USB (UART) Connector
