## Hardware setup
<br>

## Installing the board files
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
### Building the kernel

The kernel was built with Petalinux 2022.2.
1. Open command prompt and source petalinux settings
```
source <your_path>/petalinux/settings.sh
```
2. In you working directory create a petalinux project 
```
petalinux-create -t project -s template/BSP/petalinux/*.bsp
```
3. Build the project
```
petalinux-build
```
4. Replace images/linux/zynqmp_fsbl.elf with template/BSP/software/bin/zynqmp_fsbl.elf as it contains some board configuration
```
cp <your_path>/template/BSP/software/bin/zynqmp_fsbl.elf <your_path>/template/BSP/petalinux/images/linux/zynqmp_fsbl.elf
```
5. In JTAG mode, run petalinux:
```
petalinux-boot --jtag --fpga --u-boot --kernel --hw_server-url <your_ipaddr>:3121
```
<br>

## Booting
### QSPI
### JTAG
### SD