## Create the Processor System using _Platform Designer_

In this step, we create the Processor sub-system and add to it the previously created diaplat and peripheral sub-systems.

- Open _Platform Designer_ from _Quartus Prime_ via one of the two methods below:   
  
   - `Tools -> Platform Designer` menu, or 
   - Click on its icon <img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/qsys_symbol.png" width="25" /> 
in the tool bar.&nbsp;&nbsp;An __Open System__ window opens where you specify the name of the Platform Designer System. 
   - Click this icon <img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/create_new.png" width="50"/> on the __Platform Designer system__ selection and name it __ghrd_hps_system__ and click __Create__. Click __Create__ again in the __Open System__ Window.
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/open_system.png" width="700" hspace="70" />

- After the __Create New System Completed__ window is done successfully, click __Close__.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/system_bd.png" width="550" hspace="40" /> 

- Remove the __clock_in_ IP from the __System View__, and answer __Yes__.

<br>

### Add HPS and peripheral modules from the IP Catalog

<br>

#### Add the HPS IP (Hard Processor System IP)

Expand the `Processors and Peripherals -> Hard Processor Systems` and double-click **Hard Processor System Intel Agilex 5 FPGA IP** to add it to the system. 

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/add_hps.png" width="350" hspace="30" />  
<br><br>  

The HPS peripherals used in the GHRD are:
- Via the 48-pin HPS MUX pins:
   - UART0, I2C0, GPIOA[11:6], USB1, SDMMC (as SD Card), EMAC2+MDIO2.
- Via the FPGA fabric pins:
   - EMAC0+MDIO0, I2C1, SPIM0, GPIOB[11,10,4].

This action opens the **HPS** configuration window.

- In the **FPGA Interfaces** tab, 
   - un-check all boxes in the __General__ section.  
   - In the **FPGA to HPS Subordinate** section, change settings to:
     - set **Interface Specification** to AXI-4
     - set **Enable/Data Width** to 256-bit
     - set **Interface Address Width** to 31-bit 2GB
   - In the **FPGA to SDRAM Subordinate** section, change settings to:
     - set **Enable/Data Width** to to 64-bit
     - set **Interface Address Width** to 32-bit 4GB
   - In the **HPS to FPGA Manager** section, change settings to:
     - set **Enable/Data Width** to to 32-bit
     - set **Interface Address Width** to 32-bit 4GB
   - In the **Lightweight HPS to FPGA Manager** section, change settings to:
     - set **Enable/Data Width** to to 32-bit
     - set **Interface Address Width** to 29-bit 512MB
   - In the **DMA Peripheral Request** section, leave all setting at the default **No**.
   - In the Interrupts section, check the box to **Enable FPGA-to-HPS interrupts**.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/hps_fpga_interface.png" width="600" hspace="30" />  

<br>

- Select the **SDRAM** tab, 
   - Check the box __Enable EMIF INIU AXI Interface__
   - Set the __EMIF Topology__ to 1x32 bit
   - Click __Finish__.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/hps_sdram.png" width="600" hspace="30" />  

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

   - Select the **Advanced FPGA Placement** sub-tab. make the following selections:
      - EMAC 0 to Yes
      - I2C 1 to Yes
      - SPIM 0 to Yes
      - EMAC 0 Interface to GMII, EMAC 0 PHY to MDIO
      - EMAC 1 Interface to MII, EMAC 1 PHY to None
      - Click **Apply Selections**


<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/fpga_pin_mux.png" width="600" hspace="60" />  

- Select the **HPS Clocks, Resets, Power** tab, 
   - In the **Input Clocks** sub-tab, keep all defaults.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/hps_input_clocks.png" width="600" hspace="60" /> 
 
   - Select the **PLL Clocks** sub-tab,
      - In the **Peripheral Clocks** section, 
        - set EMAC 0 Clock Frequency Select to 250 Mhz
        - set EMAC 2 Clock Frequency Select to 250 Mhz
      - In the **HPS-to-FPGA User Clocks** section,
        - check the boxes to enable User 0 and User 1 clocks
        - set the H2F User0 Clock Source Selects to **MainC1** with a frequency of 250.0 MHz
        - set the H2F User1 Clock Source Selects to **MainC1** with a frequency of 100.0 MHz

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/hps_pll.png" width="600" hspace="60" />  

   - Select the **Power & Reset** sub-tab,
      - check all boxes except **Enable Watchdog Reset**
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/hps_power_reset.png" width="600" hspace="60" />  

- Click **Finish**.
- Rename the HPS module as **agilex_5_soc**.
- Rename the exported __reset_in/in_reset__ to __sys_reset__,
- Connect the __h2f_user1_clk__ to the __hps2fpga_axi_clock__, __lwhps2fpga_axi_clock__, __f2sdram_axi_clock__, __fpga2hps_clock__, and the __reset_in/clk__,
- Connect the __h2f_user0_clk__ to the __emac_timestamp_clk__ and __emac_ptp_clk__,
- Connect the __reset_in/out_reset__ port to the __agilex_5_soc's__ __hps2fpga_axi_reset__, __lwhps2fpga_axi_reset__, __f2sdram_axi_reset__, __fpga2hps_reset__ ports.
- Connect the __emif0_ch0_axi_clk__ and __emif0_csr_axi_clk__ ports to the __h2f_user1_clk__ spine,
- Connect the __emif0_ch0_axi_rst__ and __emif0_csr_axi_rst__ ports to the __reset_in/in_reset__ spine,

<br>

- Export the __agilx-5_soc/emac0_mdio__ port as ___emac0_mdio__,
- Export the __agilx-5_soc/emac0_app_rst__ port as ___emac0_app_rst__,
- Export the __agilx-5_soc/emac0__ port as ___emac0__,
- Export the __agilx-5_soc/emac2_app_rst__ port as ___emac2_app_rst__,
- Export the __agilx-5_soc/spim0__ port as ___spim0__,
- Export the __agilx-5_soc/spim0_sclk_out__ port as ___spim0_sclk_out__,
- Export the __agilx-5_soc/I2C1_scl_i__ port as ___i2c1_scl_i__,
- Export the __agilx-5_soc/I2C1_scl_oe__ port as ___i2c1_scl_oe__,
- Export the __agilx-5_soc/I2C1__ port as ___i2c1__,
- Export the __agilx-5_soc/hps_io__ port as ___hps_io__,
- Export the __agilx-5_soc/usb31_io__ port as ___usb_31_io__,

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/add_hps_bd.png" width="600" hspace="60" />  

<br>

#### Add the LPDDR4 EMIF

- Type `emif` in the _IP Catalog_ search bar and find the __External Memory Interface (EMIF) IP**,
- Double click it to add it to the System Contents. 
- In the wizard, make the following settings:
   - Uncheck the __Technology Generation__ box and set it to `LPDDR4`,
   - Set the __Device DQ Width__ to `16`,
   - Make sure the __Memory Preset__ has the `LPDDR4-2667 CL24 Single-Component 1R 1CPR 16GB` is selected
   -Click Finish

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/hps_emif.png" width="600" hspace="60" />  

- Rename it __emif_bank3a__,
- Export the __ref_clk_0__ port as __bank3a_lpddr3_refclk__,
- Export __mem_0__ port as __bank3a_lpddr4__,
- Export __oct_0__ port as __bank3a_lpddr4_oct__,

- Connect __core_init_n_0__ port to __agilex_5_soc/h2f_reset__ port,
- Connect __usr_async_clk_0__ port to __agilex_5_soc/h2f_user1_clk__ spine,
- Connect __s0_axi__ port to __agilex_5_soc/emif0_ch0_axi__ port,
- Connect __s0_axil_clk__ port to __agilex_5_soc/h2f_user1_clk__ spine,
- Connect __s0_axil_rst_n__ port to __agilex_5_soc/h2f_reset__ port,
- Connect __s0_axil__ port to __agilex_5_soc/emif0_csr_axi__ port,


<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/hps_emif_bd.png" width="600" hspace="60" />  

#### Add the on-chip SRAM

The SRAM is added to the AXI-Lite interface.

- Type `onchip` in the _IP Catalog_ search bar and find the __On-Chip Memory II (RAM or ROM) Intel FPGA IP**,
- Double click it to add it to the System Contents. 
- In the wizard, make the following settings:
   - Set __Interface type__ to AXI-4,
   - Set __Block type__ to M20K,
   - Set __S1 Data width__ to 32,
   - Set __S1 AXI Transaction ID Width__ to 7,
   - Set __Total memory size__ to 32768,
   - Uncheck the __Initialize memory content__.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/onchip_sram.png" width="600" hspace="30" />  

- Click __Finish__.
- Rename it __onchip_sram__.
- Connect its __clk1__ port to the __agilex_5_soc/h2f_user0_clk__ port,
- Connect its __reset1__ port to the __reset_in/out_reset__ port,
- Connect its __axi_s1__ port to the __agilex_5_soc/lwhps2fpga__ port.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/onchip_sram_bd.png" width="600" hspace="30" />  

<br>

#### Add the Peripheral and Video subsystems

- In the _IP Catalog_, expand the __system__ category,

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/add_system_periph_video.png" width="400" hspace="30" />  

- Double-click the __peripheral_sys__ and click __Finish__ to add it to the System Contents. Rename it __peripheral_sys__.
- Double-click the __video_sys__ and click __Finish__ to add it to the System Contents. Rename it __video_sys__.

<br>

- Connect the __h2f_user1_clk__ to the __peripheral_sys/clk__ and the __video_sys/clk__,
- Connect the __reset_in/out_reset__ port to the __peripheral_sys/reset__ and __video_sys_reset__ ports.
- Connect the __peripheral_sys'__ __dipsw_irq__, __jtag_uart_irq__, and __button_irq__ ports to the __agilex_5_soc/fpga2hps_interrupt__ port.
- Connect the __video_sys/hdmi_dmac__ port to the __agilex_5_soc/fpga2hps_interrupt__ port.
- Connect the __video_sys/mm_video_bridge_s0__ port to the __agilex_5_soc/lwhps2fpga__ port.
- Connect the __video_sys/hdmi_dmac_master__ port to the __agilex_5_soc/f2sdram__ port.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/add_system_periph_video_bd.png" width="500" hspace="30" />  

<br>

#### Add a JTAG Master for the FPGA

- Type `jtag` in the _IP Catalog_ search bar and find the __JTAG to Avalon Master Bridge Intel FPGA IP__ IP,
- Double-click it and click __Finish__ to add it to the System Contents. 
- Rename it __fpga_only_master__,
- Connect its __clk__ port to the __agilex_5_soc/h2f_user1_clk__ spine,
- Connect its __reset__ port to the __reset_in/out_reset__ spine,
- Connect its __master__ port to the __onchip_sram/axi_s1__ and __peripheral_sys/mm_peripheral_bridge_s0__ ports,
- Connect its __master_reset__ port to its __clk_reset__ port

<br>

#### Add a JTAG Master for the SDRAM
- Type `jtag` in the _IP Catalog_ search bar and find the __JTAG to Avalon Master Bridge Intel FPGA IP__ IP,
- Double-click it and click __Finish__ to add it to the System Contents. 
- Rename it __f2sdram_only_master__,
- Connect its __clk__ port to the __agilex_5_soc/h2f_user1_clk__ spine,
- Connect its __reset__ port to the __reset_in/out_reset__ spine,
- Connect its __master__ port to the __agilex_5_soc/f2sdram__ port

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/add_jtag_masters_bd.png" width="500" hspace="30" />  

<br>

### Assign Addresses

The CPU address map need to me assigned to the various peripherals.

- Click on the menu __System --> Assign Base Addresses__
- Right-click on the __video_sys__ and _Drill into Subsystem__
   - Perform System --> Assign Base Addresses
   - Return to ghrd_hps_system. <img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/pd_return.png" width="120" /> 

- Right-click on the __peripheral_sys__ and _Drill into Subsystem__
   - Perform System --> Assign Base Addresses
   - Return to ghrd_hps_system. <img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/pd_return.png" width="120" />

- With no errors in the __System Messages__ window, click the __Generate HDL__ button in the lower right corner of Platform Designer,
   - Click the __Generate__ button.
   - Click __Yes__ at the Save Changes pop-up
   - Click __Close__ in the __Generate Completed__ window.

***

**[Next - Create Top-Level Design](https://github.com/ArrowElectronics/Agilex-5/wiki/AXE5-Eagle-GHRD-create-top-level)**  
**[Back to Adding other Peripherals](https://github.com/ArrowElectronics/Agilex-5/wiki/AXE5-Eagle-GHRD-adding-other-peripherals)**  
**[Back to GHRD Top](https://github.com/ArrowElectronics/Agilex-5/wiki/Golden-Hardware-Reference-Design)** 
