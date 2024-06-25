

## Introduction

### Prerequisites

* Host machine running Linux or Windows.
* Internet connection to download the tools and clone the repositories from github. If you are behind a firewall you will need your system administrator to enable you to get to the git trees.
* Quartus Prime Pro version 24.1

### Set up the Environment

Open a shell

        $ mkdir axe5_eagle
        $ cd axe5_eagle

### Build the Golden Hardware Reference Design

This can be built under Windows or Linux. 

Clone the repository. Open a shell (niosv command shell for Windows)

        $ cd axe5_eagle
        $ git clone https://github.com/ArrowElectronics/ghrd-socfpga ghrd-socfpga
        $ cd ghrd-socfpga/axe5_eagle_ghrd

Open Quartus and load the Project

        $ File --> Open Project. Select axe5_eagle_top.

Compile the Quartus project

        $ Processing --> Start Compilation

The following file is created:
* axe5_eagle/axe5_eagle_ghrd/output_files/axe5_eagle_top.sof