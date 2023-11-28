## Add Video IP

This design uses the Analog Devices&reg; AXI_HDMI_TX IP core to implement the HDMI interface to the display monitor.

The [HDMI](https://en.wikipedia.org/wiki/HDMI) interface requires multiple IP cores from the IP Catalog

- Open _Platform Designer_ from _Quartus Prime_ via one of the two methods below:   
  
   - `Tools -> Platform Designer` menu, or 
   - Click on its icon <img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/qsys_symbol.png" width="25" /> 
in the tool bar.&nbsp;&nbsp;An __Open System__ window opens where you specify the name of the Platform Designer System. 
   - Click this icon <img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/create_new.png" width="50"/> on the __Platform Designer system__ selection and name it __video_sys__ and click __Create__. Click __Create__ again in the __Open System__ Window.
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/open_video.png" width="700" hspace="70" />

- After the __Create New System Completed__ window is done successfully, click __Close__.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/video_bd.png" width="600" hspace="40" /> 

### Add Video peripheral modules from the IP Catalog

####  Add Avalon Memory Mapped Pipeline Bridge IP
- type `avalon memory` in the _IP Catalog_ search bar and find the **Avalon Memory Mapped Pipeline Bridge Intel FPGA IP**,
- Double click it to add it to the System Contents. 
- In the wizard, make the following settings:
   - In the **Address** section, set the **Address Width** to 24,
   - Leave all other setting to their defaults.
   - Click **Finish**.
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/add_mem_bridge.png" width="600" hspace="40" /> 

   - Right-click the **mm_bridge_0** and select **Rename**. Change name to **mm_video_bridge**.
   - Double-click in the ___Export___ the column to export the **s0** as **mm_video_bridge_s0**.
   - Connect its **clk** port to **clock_in/out_clk** port,
   - Connect its **reset** port to **reset_in/out_reset** port,

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/add_mem_bridge_bd.png" width="600" hspace="40" /> 


####  Add HDMI PLL IP
- type `pll` in the _IP Catalog_ search bar and find the **IOPLL Intel FPGA** IP,
- Double-click it to add it to the System Contents. 
- In the wizard, make the following settings:
   - In the **General** tab, insure the **Reference Clock Frequency** is set to 50.0 MHz,
   - Un-check the **Enable locked output port**,
   - Change the **outclk0** **Desired Frequency** to 148.5 MHz,
   - Click **Finish**.   


<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/hdmi_pll.png" width="600" hspace="40" />  
  
- Rename it in the System Contents tab to **hdmi_pll** by right-click the name -> Rename,
- Connect its **reset** port to the **reset_in/out_reset** spine,
- Double-click in the ___Export___ the column to export the **refclk** as **hdmi_pll_refclk**.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/hdmi_pll_bd.png" width="600"  hspace="40" /> 


####  Add HDMI DMA IP
- Type `axi_dmac` in the _IP Catalog_ search bar to find it in the ___Analog Devices___ Library,
- Double-click it to add it to the **System Contents**,
- In the wizard, make the following settings then click **Finish**:
   - Change the __Source__ Type to ___Memory-Mapped AXI___
   - Change the __Destination__ Type to ___Streaming AXI___
   - Check the __Features__ boxes for __Cyclic Transfer Support__ and __2D Transfer Support__, 
   - Check the __AXI Stream interface common configuration__ box for ___AXI Stream interface has TLAST___
   - Click __Finish__.  

<br>  
  
<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/axi_dmac.png" width="600"  hspace="40" />  
  
<br>  

- Rename it in the System Contents tab to __hdmi_dmac__ by right clicking the name -> **Rename**,
- Connect its __s_axi_clock__, __m_src_axi_clock__, and __if_m_axis_aclk__ ports to the __clock_in/out_clk__ spine. 
- Connect its __s_axi_reset__, and __m_src_axi_reset__  ports to the __reset_in/out_reset__ spine. 
- Connect its __s_axi__ bus to the __mm_video_bridge/m0__ port. 
- Double-click in the ___Export___ the column to export the __interrupt_sender__ port as __hdmi_dmac__ port.
- Double-click in the ___Export___ the column to export the __m_src_axi__ bus as __hdmi_dmac_master__ bus.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/hdmi_dmac_bd.png" width="600" hspace="40" /> 

###  Add HDMI TX IP
- Type `axi_hdmi_tx` in the _IP Catalog_ search bar to find it in the ___Analog Devices___ Library, 
- Double-click it to add it to the __System Contents__, 
- Change the __FPGA TECHNOLOGY__ to __Agilex-5 E-Series and keep all other default settings in the wizard, and Click __Finish__. 

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/hdmi_tx.png" width="600" hspace="40" /> 

- Rename it in the System Contents tab to __axi_hdmi_tx__.
- Connect its __s_axi_clock__, and __vdma_clock__ ports to the __clock_in/out_clk__ spine. 
- Connect its __s_axi_reset__, and __vdma_reset__  ports to the __reset_in/out_reset__ spine. 
- Connect its __vdma_if__ bus to the __axi__dmac/m_axis__ bus.
- Connect its __s_axi__ bus to the __mm_video_bridge/m0__ bus.
- Connect its __hdmi_clock__ to the __hdmi_pll/outclk0__ port.
- Double-click the __Export__ column of the ___hdmi_if___ and name it ___hdmi___.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/ghrd/hdmi_tx_bd.png" width="600" hspace="40"/>  

Save the video_sys.qsys using __File --> Save__, __Close__, then exit Platform Designer.

When asked to __Generate Now?__, click __No__.

<br>  

***   


**[ Next - Adding Other Peripherals sub-system](https://github.com/ArrowElectronics/Agilex-5/wiki/AXE5-Eagle-GHRD-adding-other-peripherals)**   
**[ Back to Create the project framework](https://github.com/ArrowElectronics/Agilex-5/wiki/AXE5-Eagle-GHRD-create-project)**   
**[ Back to GHRD top](https://github.com/ArrowElectronics/Agilex-5/wiki/Golden-Hardware-Reference-Design)**  

