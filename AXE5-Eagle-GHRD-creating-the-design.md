# Creating the Design

## Required Top-Level Files

In order to simplify the process, we provide 3 top-level files which are specific to the _AXE5-Eagle_ board.

This section describes how to download these design files from the github repository and create the project from the ground up.

Files needed:

| File | Description |
| --- | --- |
|axe5_eagle_top.v | top-level Verilog file |
|agx5e065_pin_assignment.tcl| Pin Assignment |
|ip_generate.tcl | IP generation script |
  
## Acquiring Source Files

Create a folder on your Windows PC, where the hdl repository can be cloned from github.

* Open a shell in the VM player (Ctrl+Alt+T)

        $ cd ~

        $ mkdir datastorm_daq  && cd datastorm_daq
  
- clone the HDL repository 

        $ git clone https://github.com/ArrowElectronics/hdl.git 

  
- then do the following to update the files in the working tree...  

        $ cd hdl  
        $ git checkout R20.1_TE_DSD_1.0

- The 4 files listed in the table above are in __~/datastorm_daq/hdl/projects/arrow_ghrd/tei0022/partial_source__


<br>  

**[Next - Create Project Framework](https://github.com/ArrowElectronics/Agilex-5/wiki/AXE5-Eagle-GHRD-create-project)**  
**[Back to Golden Hardware Reference Design](https://github.com/ArrowElectronics/Agilex-5/wiki/Golden-Hardware-Reference-Design)**