Other peripherals which the user may find useful are added and the finishing touches are done to the Platform Designer build.

[Add Avalon Memory Mapped Pipeline Bridge](#add-the-avalon-memory-mapped-pipeline-bridge-ip)\
[Add System ID Peripheral](#add-the-System-id-peripheral-ip)\
[Add JTAG UART](#add-jtag_uart-ip)\
[Add Push Button IP](#add-push-button-ip)\
[Add DIP Switch IP](#add-dip-switch-ip)\
[Add RGB LED0 IP](#add-grb-led0-ip)\
[Assign Base Addresses](#assign-base-addresses)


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

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/add_mem_bridge.png" width="500" hspace="30" /> 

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

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/sys_id.png" width="500" hspace="30" /> 

- Right-click **sysid_qsys_0** and select __Rename__ to __sys_id__.
- Connect its __clk__ port to __clock_in/out_clk__ spine,
- Connect its __reset__ port to the __reset_in/out_reset__ spine. 
- Connect its __control_slave__ port to __mm_bridge/m0__ port

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/sys_id_bd.png" width="600" hspace="30" /> 

## Add jtag_uart IP
- Find the **JTAG UART Intel FPGA IP** in the IP Catalog. 
- Double-click it to add it to the **System Contents**. 
- Click **Finish**.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/jtag_uart.png" width="500" hspace="30" /> 

- Rename it **jtag_uart**. 
- Connect its __clk__ port to __clock_in/out_clk__ spine,
- Connect its __reset__ port to the __reset_in/out_reset__ spine. 
- Connect its __avalon_jtag_slave__ port to __mm_bridge/m0__ spine.
- Export its __irq__ port as __jtag_uart_irq__.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/jtag_uart_bd.png" width="600" hspace="30" /> 

## Add Push Button IP
- Find the **PIO (Parallel I/O) Intel FPGA IP** in the IP Catalog. 
- Double-click it to add it to the **System Contents**. 
- Set the Width to __2__ and the Direction to __Input__,
- Check the __Synchronously capture__ and __Enable bit-clearing__ boxes in the __Edge capture register__ section and set the Edge Type to __FALLING__,
- Check the __Generate IRQ__ box and set the IRQ Type to __EDGE__
- Click __Finish__.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/push_button.png" width="500" hspace="30" /> 

- Rename it **button_pio**. 
- Connect its __clk__ port to __clock_in/out_clk__ spine,
- Connect its __reset__ port to the __reset_in/out_reset__ spine. 
- Connect its __s1__ port to __mm_bridge/m0__ spine.
- Export its __irq__ port as __button_irq__.
- Export its __external_connections__ as __push_button__.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/push_button_bd.png" width="600" hspace="30" /> 


## Add DIP Switch IP
- Find the **PIO (Parallel I/O) Intel FPGA IP** in the IP Catalog. 
- Double-click it to add it to the **System Contents**. 
- Set the Width to __2__ and the Direction to __Input__,
- Check the __Synchronously capture__ and __Enable bit-clearing__ boxes in the __Edge capture register__ section and set the Edge Type to __ANY__,
- Check the __Generate IRQ__ box and set the IRQ Type to __EDGE__
- Click __Finish__.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/dip_switch.png" width="500"  hspace="30" /> 

- Rename it **dipsw_pio**. 
- Connect its __clk__ port to __clock_in/out_clk__ spine,
- Connect its __reset__ port to the __reset_in/out_reset__ spine. 
- Connect its __s1__ port to __mm_bridge/m0__ spine.
- Export its __irq__ port as __dipsw_irq__.
- Export its __external_connections__ as __dipsw__.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/dip_switch_bd.png" width="600"  hspace="30" /> 


## Add LED IP
- Find the **PIO (Parallel I/O) Intel FPGA IP** in the IP Catalog. 
- Double-click it to add it to the **System Contents**. 
- Set the Width to `3` and the Direction to **Output**
- Click **Finish**.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/rgb_led.png" width="500"  hspace="30" />

- Rename it **rgb_led0**. 
- Connect its __clk__ port to __clock_in/out_clk__ spine,
- Connect its __reset__ port to the __reset_in/out_reset__ spine. 
- Connect its __s1__ port to __mm_bridge/m0__ spine.
- Export its __external_connections__ as __rgb_led0__.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/rgb_led0_bd.png" width="600"  hspace="30" />



## Assign Base Addresses

Normally, IP base addresses are assigned in Platform Designer by clicking the menu bar, selecting `System -> Assign Base Addresses`.
**BUT** in this case, we need to assign the base addresses manually and lock them because the Linux device tree is expecting them to be assigned at specific addresses. To do this double-click the address in the **Base** column, modify it per the table below, then click the open **lock** icon to the left of it to lock and prevent the system from modifying the address. Note: The end address is automatically recalculated and updated by the system.  

Interrupt and their numbers, for each IP block, will be assigned at the higher level with the HPS instantiated. 
   
| Port | Base Address |
|------|--------------|
| rgb_led0 | 0x0000_0000 |
| dipsw_pio | 0x0000_0010 |
| button_pio | 0x0000_0020 |   
| sys_id | 0x0000_0030 |
| jtag_uart | 0x0000_0038 |


## Conclude settings in Platform Designer


- Click **File --> Save** then __Close" in the __Save System Completed__ window. 
- Exit Platform Designer.

<br>  

***  


**[ Next - Creating Top-Level Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-create-top-level)**  
**[Back to Adding Display IP](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-add-display)**  
**[Back to GHRD Top](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-Hardware-Reference-Design)** 






























































































































































































