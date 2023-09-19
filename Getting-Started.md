# Getting Started
## Hardware setup
<br>

# Installing the board files
To install the board files:

>copy *https://github.com/SundanceMultiprocessorTechnology/template/tree/main/board_files/BOARD_NAME*
to *<xilinx_installation_folder>/Vivado/2022.2/data/xhub/boards/Sundance*
<br>

## Firmware and Software setup
### Pre built
### Building the firmware
The firmware was built with vivado 2022.2

The board files should be installed before building the firmware.

All the files necessary to rebuild the firmware are in the firmware folder.

The hardware design is automatically generated using scripts:

1. Open Vivado

2. In the tcl console type
```
cd <your_path>/template/BSP/firmware
source ./*.tcl
```
### Building Kernel
<br>

## Booting
### QSPI
### JTAG
### SD