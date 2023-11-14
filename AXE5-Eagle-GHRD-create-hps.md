## Create the Processor System using _Platform Designer_

- Open _Platform Designer_ from _Quartus Prime_ via one of the two methods below:   
  

   - `Tools -> Platform Designer` menu, or 
   - Click on its icon <img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/qsys_symbol.png" width="25" /> 
in the tool bar.&nbsp;&nbsp;An __Open System__ window opens where you specify the name of the Platform Designer System. 
   - Click this icon <img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/create_new.png" width="50"/> on the __Platform Designer system__ selection and name it __ghrd_hps_system__ and click __Create__. Click __Create__ again in the __Open System__ Window.
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/open_system.png" width="800" hspace="70" />

- After the __Create New System Completed__ window is done successfully, click __Close__.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/system_bd.png" width="800" hspace="40" /> 

### Add peripheral modules from the IP Catalog

#### Add the HPS IP (Hard Processor System IP)

Expand the `Processors and Peripherals -> Hard Processor Systems` and double-click **Hard Processor System Intel Agilex 5 FPGA IP** to add it to the system. 

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/add_hps.png" width="800" hspace="30" />  
<br><br>  

This action opens the **HPS** configuration window.

- In the **FPGA Interfaces** tab, 
   - un-check all boxes in the __General__ section.  
   - In the **FPGA to HPS Subordinate** section, change settings to:
     - **Interface Specification** to AXI-4
     - **Enable/Data Width** to 256-bit
     - **Interface Address Width** to 31-bit 2GB
   - In the **FPGA to SDRAM Subordinate** section, change settings to:
     - **Enable/Data Width** to to 64-bit
     - **Interface Address Width** to 32-bit 4GB
   - In the **HPS to FPGA Manager** section, change settings to:
     - **Enable/Data Width** to to 32-bit
     - **Interface Address Width** to 32-bit 4GB
   - In the **Lightweight HPS to FPGA Manager** section, change settings to:
     - **Enable/Data Width** to to 32-bit
     - **Interface Address Width** to 29-bit 512MB
   - In the **DMA Peripheral Request** section, leave all setting at the default **No**.
   - In the Interrupts section, check the box to **Enable FPGA-to-HPS interrupts**.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/hps_fpga_interface.png" width="700" />  
<br><br>  

- Select the **FPGA Interfaces** tab, 
   - Wait until 23.4 to add EMIF here

- Select the **SDRAM** tab, 
   - Wait until 23.4 to add EMIF here

- Skip to selecting the **Pin Mux and Peripherals** tab, 
   - In the **Advanced IP Placement** sub-tab. make the following selections:
      - HPS_IOA_1 to HCLK:HPS_OSC_CLK
      - HPS_IOA_2 to NONE
      - HPS_IOA_3 to UART0:TX
      - HPS_IOA_4 to UART0:RX
      - HPS_IOA_5 to I2C0:SDA
      - HPS_IOA_6 to I2C0:SCL
      - HPS_IOA_7 to GPIO0:IO6
      - HPS_IOA_8 to GPIO0:IO7
      - HPS_IOA_9 to GPIO0:IO8
      - HPS_IOA_10 to GPIO0:IO9
      - HPS_IOA_11 to GPIO0:IO10
      - HPS_IOA_12 to GPIO0:IO11
      - HPS_IOA_13 to USB1:CLK
      - HPS_IOA_14 to USB1:STP
      - HPS_IOA_15 to USB1:DIR
      - HPS_IOA_16 to USB1:DATA0
      - HPS_IOA_17 to USB1:DATA1
      - HPS_IOA_18 to USB1:NXT
      - HPS_IOA_19 to USB1:DATA2
      - HPS_IOA_20 to USB1:DATA3
      - HPS_IOA_21 to USB1:DATA4
      - HPS_IOA_22 to USB1:DATA5
      - HPS_IOA_23 to USB1:DATA6
      - HPS_IOA_24 to USB1:DATA7
      - HPS_IOB_1 to SDMMC:DATA0
      - HPS_IOB_2 to SDMMC:DATA1
      - HPS_IOB_3 to SDMMC:CCLK
      - HPS_IOB_4 to NONE
      - HPS_IOB_5 to GPIO1:IO4
      - HPS_IOB_6 to SDMMC:DATA2
      - HPS_IOB_7 to SDMMC:DATA3
      - HPS_IOB_8 to SDMMC:CMD
      - HPS_IOB_9 to MDIO2:MDIO
      - HPS_IOB_10 to MDIO2:MDC
      - HPS_IOB_11 to GPIO1:IO10
      - HPS_IOB_12 to GPIO1:IO11
      - HPS_IOB_13 to EMAC2:TX_CLK
      - HPS_IOB_14 to EMAC2:TX_CTL
      - HPS_IOB_15 to EMAC2:RX_CLK
      - HPS_IOB_16 to EMAC2:RX_CTL
      - HPS_IOB_17 to EMAC2:TXD0
      - HPS_IOB_18 to EMAC2:TXD1
      - HPS_IOB_19 to EMAC2:RXD0
      - HPS_IOB_20 to EMAC2:RXD1
      - HPS_IOB_21 to EMAC2:TXD2
      - HPS_IOB_22 to EMAC2:TXD3
      - HPS_IOB_23 to EMAC2:RXD2
      - HPS_IOB_24 to EMAC2:RXD3
      - Click __Apply Selections__.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/hps_pin_mux.png" width="750" hspace="60" />  

   - In the **Advanced FPGA Placement** sub-tab. make the following selections:
      - EMAC 0 to Yes
      - I2C 1 to Yes
      - SPIM 0 to Yes
      - EMAC 0 Interface to GMII, EMAC 0 PHY to MDIO
      - EMAC 1 Interface to MII, EMAC 1 PHY to None
      - Click **Apply Selections**


<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/fpga_pin_mux.png" width="750" hspace="60" />  

- Select the **HPS Clocks, Resets, Power** tab, 
   - In the **Input Clocks** sub-tab, keep all defaults.
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/hps_input_clocks.png" width="750" hspace="60" />  
   - In the **PLL Clocks** sub-tab,
      - In the **Peripheral Clocks** section, 
        - set EMAC 0 Clock Frequency Select to 250 Mhz
        - set EMAC 2 Clock Frequency Select to 250 Mhz
      - In the **HPS-to-FPGA User Clocks** section,
        - check the boxes to enable User 0 and User 1 clocks
        - set the H2F User0 Clock Source Selects to **MainC1** with a frequency of 250.0 MHz
        - set the H2F User1 Clock Source Selects to **MainC1** with a frequency of 100.0 MHz
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/hps_pll.png" width="750" hspace="60" />  

   - In the **Power & Reset** sub-tab,
      - check all boxes except **Enable Watchdog Reset**
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/hps_power_reset.png" width="750" hspace="60" />  

- Select the **Peripheral Pins** tab and set the peripheral pins as follows:  
     | Controller | Pin | Setting | Mode | Setting |
     |:---|:---|:---|:---|:--|  
     | Ethernet Media Access Controller |_EMAC1 pin_ | `HPS I/O Set 0`| _EMAC1 mode_ | `RGMII` |  
     | Quad SPI Flash Controller | _QSPI pin_ | `HPS I/O Set 0` | _QSPI mode_ | `1SS` |  
     | SD/MMC Controller | _SDIO pin_ | `HPS I/O Set 0` | _SDIO mode_ | `4-bit Data` |  
     | USB Controller | _USB1 pin_ | `HPS I/O Set 0` | _USB1 PHY interface mode_ | `SDR with PHY clock output mode` |  
     | UART Controller | _UART0 pin_ | `HPS I/O Set 0` | _UART0 mode_ | `No Flow Control` |  
     | I2C Controller | _I2C0 pin_ | `HPS I/O Set 1` | _I2C1 pin_ | `HPS I/O Set 0` |  

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/peripheral_pins_VM.png" width="700" />  
<br><br>   

- Scroll down to the bottom of the **Peripheral Pins** window until the **Peripheral Mux Table** is visible.  
- Scroll the table to the right until the GPIO column is visible and click the following pins:
  - GPIO00  
  - GPIO09  
  - GPIO35  
  - GPIO40-44  
  - GPIO48  
  - GPIO53-59  
  - GPIO61  
  - GPIO65

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/peripheral_mx_table.png" width="800" />  
<br><br>  
 
- Select the **HPS Clocks** tab and keep all settings in the **Input Clocks** sub-tab at defaults.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/input_clocks_VM.png" width="500" />  
<br><br>  

- Select the **Output Clocks** sub-tab and change the following selections from their defaults: 
   - In the **Main PLL Output Clocks** section, change the **Configuration/HPS-to-FPGA user 0 clock frequency** to `80.0 MHz` 
   - In the **HPS-to-FPGA User Clocks** section, check only the box for **Enable HPS-to-FPGA user 1 clock**

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/output_clocks_VM.png" width="500" />  
<br><br>  

- Select the **SDRAM** tab. 
   - In the **PHY Settings** sub-tab, set:    
      - **Memory clock frequency** to `333.3 MHz`  
      - **PLL reference clock frequency** to `25MHz`

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/sdram_phy_settings_VM.png" width="500" />  
<br><br>  

- Select the **Memory Parameters** sub-tab and set the following:  
  

   | Parameter | Setting |  
   |:--|:--|  
   | **Memory device speed grade** | 800.0 MHz |
   | **Total interface width** | 32 (which will automatically update the Number of DQS groups to 4)| 
   | **Row address width** | 15 | 
   | **Column address width** | 10 |   
   | **Memory CAS latency setting** | 5 | 
   | **ODT Rtt nominal value** | RZQ/6 |   
   | **Memory write CAS latency setting** | 5 |

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/sdram_memory_parameters_VM_rev03_hw.png" width="500" />  
<br><br>  

- Select the **Memory Timing** sub-tab and set the values as shown in the figure below:

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/sdram_memory_timing_VM.png" width="500" />  
<br><br>  

- Select the **Board Settings** sub-tab. 
   - In the **Board Skews** section change the setting to match the figure below:

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/sdram_board_settings_VM.png" width="500" />  
<br><br>  

- Click **Finish** in the bottom right corner of the window.

In the **System Contents** tab do the following:
- Rename the **clk_0** module to **sys_clk** by right-clicking the name -> Rename,
- Rename the **hps_0** module to **sys_hps**, 
- Double-click in the **memory** row **Export** column and call it **sys_hps_memory**,
- Double-click in the **hps_io** row **Export** column and call it **sys_hps_hps_io**,
- Double-click in the **h2f_reset** row **Export** column and call it **sys_hps_h2f_reset**,
- Under **sys_clk** row, double-click the **Export** column in **clk_in** row and rename it **sys_clk**,
- Still under **sys_clk**, double-click in **Export** column in **clk_in_reset** row and rename it **sys_rst**,
- Form signal connections. \
__Note:__ For this and future steps, all signals with possible connection paths are shown with light grey line segments. Each possible connection point is shown as an empty bubble at the vertex of the line segments. Form a connection by clicking on this bubble and then the line turns dark black to show the completed connection. Hover the mouse over the vertex to see the names of the signals of the connection. 

   - Now connect the **sys_hps_h2f_user1_clock** to the following signals under the Hard Processor System **sys_hps**:
      - **f2h_sdram0_clock** 
      - **f2h_sdram1_clock**
      - **f2h_sdram2_clock**
      - **h2f_axi_clock**
      - **f2h_axi_clock**
      - **h2f_lw_axi_clock**

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/sys_hps_VM.png" width="700" />  
  
<br>  
<br>  

***
<br>  
<br>  

**[Next - Adding Display IP](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-add-display)**  
**[Back to Create the Project Framework](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-create-project)**  
**[Back to GHRD Top](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-Hardware-Reference-Design)** 
