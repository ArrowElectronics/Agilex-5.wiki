Other peripherals which the user may find useful are added and the finishing touches are done to the Platform Designer build.

[Add Avalon Memory Mapped Pipeline Bridge](#add-the-avalon-memory-mapped-pipeline-bridge-ip)\
[Add System ID Peripheral](#add-the-System-id-peripheral-ip)\
[Add JTAG UART](#add-jtag_uart-ip)\
[Add Push Button IP](#add-push-button-ip)\
[Add DIP Switch IP](#add-dip-switch-ip)\
[Add RGB LED0 IP](#add-grb-led0-ip)\
[Add RGB LED1 IP](#add-grb-led1-ip)\
[Add RGB LED2 IP](#add-grb-led2-ip)\
[Add RGB LED3 IP](#add-grb-led3-ip)\
[Assign Base Addresses and Interrupt Numbers](#assign-base-addresses-and-interrupt-numbers)


- Open _Platform Designer_ from _Quartus Prime_ via one of the two methods below:   
  
   - `Tools -> Platform Designer` menu, or 
   - Click on its icon <img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/qsys_symbol.png" width="25" /> 
in the tool bar.&nbsp;&nbsp;An __Open System__ window opens where you specify the name of the Platform Designer System. 
   - Click this icon <img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/create_new.png" width="50"/> on the __Platform Designer system__ selection and name it __peripheral_sys__ and click __Create__. Click __Create__ again in the __Open System__ Window.
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/open_peripherals.png" width="700" hspace="70" />

- After the __Create New System Completed__ window is done successfully, click __Close__.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/peripherals_bd.png" width="600" hspace="40" /> 

## Add Avalon Memory Mapped Pipeline Bridge IP
- Find the IP in the IP Catalog by typing **pipeline bridge" in the search field.
- Double-click it to add it to the **System Contents**. 
- In the wizard, change the **Address width** parameter to 24.
- Click **Finish**.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/add_mem_bridge.png" width="600" hspace="30" /> 

- Right-click **mm_bridge_0** and select __Rename__ to __mm_bridge__
- Connect its **clk** port to **clock_in/out_clk** spine. 
- Connect its **reset** port to the **reset_in/out_reset** spine. 
- Export its **s0** bus as **mm_peripheral_bridge_s0**

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/add_periph_mem_bridge_bd.png" width="600" hspace="30" /> 

## Add the System ID Peripheral IP
- Find the **System ID Peripheral Intel FPGA IP** in the IP Catalog. 
- Double-click it to add it to the **System Contents**. 
- In the wizard, change the **32 bit System ID** parameter to `0xa5e065be`
- Click **Finish**.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/sys_id.png" width="600" hspace="30" /> 

- Right-click **sysid_qsys_0** and select __Rename__ to __sys_id__.
- Connect its __clk__ port to __clock_in/out_clk__ spine,
- Connect its __reset__ port to the __reset_in/out_reset__ spine. 
- Connect its __control_slave__ port to __mm_bridge/m0__ port

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/sys_id_bd.png" width="600" hspace="30" /> 

## Add jtag_uart IP
- Find the **JTAG UART Intel FPGA IP** in the IP Catalog. 
- Double-click it to add it to the **System Contents**. 
- Click **Finish**.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/jtag_uart.png" width="600" hspace="30" /> 

- Rename it **jtag_uart**. 
- Connect its __clk__ port to __clock_in/out_clk__ spine,
- Connect its __reset__ port to the __reset_in/out_reset__ spine. 
- Connect its __avalon_jtag_slave__ port to __mm_bridge/m0__ spine.
- Export its __irq__ port as __jtag_uart_irq__.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/jtag_uart_bd.png" width="600" hspace="30" /> 


## Add DIP Switch IP
- Find the **PIO IP** in the IP Catalog. 
- Double-click it to add it to the **System Contents**. 
- Set the Width to `2` and the Direction to `Input`
- Check both boxes in the **Edge capture register** section and set the **Edge Typ:** to **ANY**
- Check the **Generate IRQ** box and set the **IRQ Type:** to **LEVEL**
- Click **Finish**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/dip_switch_VM.png" width="600" /> 

- Rename it **dipsw_pio**. 
- Connect its **clk** port to **sys_hps/h2f_user1_clock** spine. 
- Connect its **reset** port to the **sys_clk/clk_reset** spine. 
- Connect its **s1** bus to the **sys_hps/h2f_lw_axi_master** bus.
- Connect its **irq** port to both **sys_hps/f2h_irq0** and **sys_hps/f2h_irq1** ports
- Double-Click in the Export column of **external_connections** and press the **enter** key

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/dip_switch_connections_VM.png" width="700" /> 


## Add LED IP
-Find the **PIO IP** in the IP Catalog. 
- Double-click it to add it to the **System Contents**. 
- Set the Width to `2` and the Direction to **Output**
- Click **Finish**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/led_VM.png" width="600" /> 

- Rename it **led_pio**. 
- Connect its **clk** port to **sys_hps/h2f_user1_clock** spine. 
- Connect its **reset** port to the **sys_clk/clk_reset** spine. 
- Connect its **s1** bus to the **sys_hps/h2f_lw_axi_master** bus.
- Double-Click in the Export column of **external_connections** and press the **enter** key

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/led_connections_VM.png" width="700" /> 


## Add Push Button IP
-Find the **PIO IP** in the IP Catalog. 
- Double-click it to add it to the **System Contents**. 
- Set the Width to **1** and the Direction to **Input**
- Check the **Synchronously capture** boxe in the **Edge capture register** section and set the Edge Type to **FALLING**
- Check the **Generate IRQ** box and set the IRQ Type to **EDGE**
- Click **Finish**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/push_button_VM.png" width="600" /> 

- Rename it **button_pio**. 
- Connect its **clk** port to **sys_hps/h2f_user1_clock** spine. 
- Connect its **reset** port to the **sys_clk/clk_reset** spine. 
- Connect its **s1** bus to the **sys_hps/h2f_lw_axi_master** bus.
- Connect its **irq** port to both **sys_hps/f2h_irq0** and **sys_hps/f2h_irq1** ports
- Double-Click in the Export column of **external_connections** and press the **enter** key

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/push_button_connections_VM.png" width="700" /> 


## Assign Base Addresses and Interrupt Numbers

Normally, IP base addresses are assigned in [Platform Designer](https://www.youtube.com/watch?v=6srZw3kGXA8&list=PL0pU5hg9yniZ2ka-XBXROXNR0pAEAEFCB&index=12) by clicking the menu bar, selecting `System -> Assign Base Addresses`.
**BUT** in this case, we need to assign the base addresses manually and lock them because the Linux device tree is expecting them to be assigned at specific addresses. To do this double-click the address in the **Base** column, modify it per the table below, then click the open **lock** icon to the left of it to lock and prevent the system from modifying the address. Note: The end address is automatically recalculated and updated by the system.  

Interrupt numbers for each IP block are shown in the IRQ column inside an edit box at the vertex of the line segments. An IP block can interrupt either CPU or both. In this case, each interrupt connects to both CPUs. Modify the IRQs by clicking on the edit box in the vertex and modifying the number, insuring that both IRQs for a given IP block match. 
   
| Port | Base Address | Interrupt (if applicable) |
|------|--------------|-----------|
| hdmi_dmac_0 | 0x0009_0000 | IRQ #4 |   
| axi_hdmi_tx_0 | 0x000a_0000 | N/A |
| sys_id | 0x0001_0000 | N/A |
| jtag_uart | 0x0001_0010 | IRQ #0 |
| dipsw_pio | 0x0001_0030 | IRQ #2 |
| led_pio | 0x0001_0040 | N/A |
| button_pio | 0x0001_0020 | IRQ #1|    


<br>  

  

<!--  
   - Assign axi_dmac_0 to Base address 0x0009_0000 and IRQ #4
   - Assign axi_hdmi_tx_0 to Base address 0x000a_0000
   - Assign sys_id to Base address 0x0001_0000
   - Assign jtag_uart to Base address 0x0001_0010 and IRQ #0
   - Assign dipsw_pio to Base address 0x0001_0030 and IRQ #2
   - Assign led_pio to Base address 0x0001_0040
   - Assign button_pio to Base address 0x0001_0020 and IRQ #1  
-->  

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/base_address_VM.png" width="850" /> 

## Conclude settings in Platform Designer

If there are no messages in red color (or error messages), do the following:
- Click the **Generate HDL** button in the bottom right of the window, 
- Click **Generate** in the **Generation window** that pops up,
- Click **Close** in the **Save System** window,
- Click **Close** when the **Generate** window finishes.
- Optionally, close the [Platform Designer](https://github.com/ArrowElectronics/data-storm-daq/blob/master/quartus%20prime%20standard%2018_1/ug-qps-platform-designer_18_1.pdf) by clicking **Finish** in the lower right corner of the window.


<br>  

***  
<br>  
<br>  

**[ Next - Creating Top-Level Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-create-top-level)**  
**[Back to Adding Display IP](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-add-display)**  
**[Back to GHRD Top](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-Hardware-Reference-Design)** 






























































































































































































