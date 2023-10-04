# Software requirement
| Software  | Version |
| --------- | ------- |
| Vivado    | 2022.2  |
| Vitis     | 2022.2  |
| Petalinux | 2022.2  |

# Hardware setup
USB cable for JTAG 
<br>

# Installing the board files
The board files should be installed before building the firmware.
To install the board files:

>copy *<project_folder>/board_files/BOARD_NAME*
to *<xilinx_installation_folder>/Vivado/2022.2/data/xhub/boards/Sundance*
<br>

# Firmware and Software setup
Pre-built files can be used to quickly get the board up and running. 

The hardware design and software can also be automatically generated using scripts.

## Pre-built
| File             | File extension | Location                                                | Desciption                                                        |
| ---------------- | -------------- | ------------------------------------------------------- | ----------------------------------------------------------------- |
| BIN File         | *.bin          | <project-folder>\BSP\2022.2\prebuilt\boot               | File to boot the board                                            |
| BIT File         | *.bit          | <project-folder>\BSP\2022.2\prebuilt\firmware           | File to configure the FPGA                                        |
| HDF File         | *.xsa          | <project-folder>\BSP\2022.2\prebuilt\firmware           | Hardware platform description file needed for Vitis and Petalinux |
| software File    | *.elf          | <project-folder>\BSP\2022.2\prebuilt\software\baremetal | Software application for zynq ARM cores                           |
| boot script file | *.scr          | <project-folder>\BSP\2022.2\prebuilt\petalinux          | Boot script file                                                  |
| OS image file    | *.ub           | <project-folder>\BSP\2022.2\prebuilt\petalinux          | Image with linux kernel                                           |

## Building the firmware
The firmware was built with vivado 2022.2

All the files necessary to rebuild the firmware are in the [firmware folder](https://github.com/SundanceMultiprocessorTechnology/template/tree/main/BSP/2022.2/firmware).

To rebuild the firmware:
1. Open Vivado

2. In the tcl console type
```
> cd <project_folder>/BSP/2022.2/firmware
> source ./*.tcl
```
3. Then generate the bitstream: *Flow Navigator* -> *PROGRAM AND DEBUG* -> *Generate Bitstream*


Alternatively:
1. Open Vivado

2. *File* -> *Project* -> *Open...* and browse to the *<project_folder>/BSP/2022.2/firmware/*.xpr*

3. Then generate the bitstream: *Flow Navigator* -> *PROGRAM AND DEBUG* -> *Generate Bitstream*


## Building the baremetal software
The software was built with Vitis 2022.2.

All the files necessary to rebuild the baremetal software are in the [software/baremetal folder](https://github.com/SundanceMultiprocessorTechnology/template/tree/main/BSP/2022.2/software/baremetal).
<br>

## Building the kernel

The kernel was built with Petalinux 2022.2.

All the files necessary to rebuild the kernel are in the [petalinux folder](https://github.com/SundanceMultiprocessorTechnology/template/tree/main/BSP/2022.2/petalinux)

To rebuild the kernel:
1. Open command prompt and source petalinux settings
```
> source <your_path>/petalinux/settings.sh
```
2. In you working directory create a petalinux project 
```
> petalinux-create -t project -s <project_folder>/BSP/2022.2/petalinux/*.bsp
```
3. Build the project
```
> petalinux-build
```
4. Replace _images/linux/zynqmp_fsbl.elf_ with _<project_folder>/BSP/2022.2/software/bin/zynqmp_fsbl.elf_ as it contains some board configuration
```
> cp <project_folder>/BSP/2022.2/software/bin/zynqmp_fsbl.elf <project_folder>/BSP/2022.2/petalinux/images/linux/zynqmp_fsbl.elf
```
<br>

# Booting
## JTAG
Make sure JTAG mode is selected.

In petalinux:
```
> petalinux-boot --jtag --fpga --u-boot --kernel --hw_server-url <your_ipaddr>:3121
```

## QSPI
**Programming the flash**

The flash needs to be programmed only once. It can be reprogrammed if the BOOT.bin has changed.

1. Select JTAG mode
2. In Vitis go to 
*Xilinx -> Program Flash*
3. Use the following settings:

|            |                                                   |
| ---------- | ------------------------------------------------- |
| Project    | your current project                              |
| Connection | your JTAG connection                              |
| Device     | Auto Detect                                       |
| Image File | <project_folder>/BSP/2022.2/boot/BOOT.bin         |
| Offset     |                                                   |
| Flash Type | qspi-x4-single                                    |
| Init File  | <project_folder>/BSP/2022.2/software/bin/fsbl.elf |

4. Select QSPI mode
5. Turn the board off and on. The board boots in the serial console.


## SD 
1. Copy _<project_folder>/BSP/2022.2/boot/BOOT.bin_, _<project_folder>/BSP/2022.2/petalinux/images/linux/image.ub_ and _<project_folder>/BSP/2022.2/petalinux/images/linux/boot.scr_ to your SD card BOOT partition.
2. Insert the SD card in the SD reader on the board.
3. Select the SD boot mode
4. Turn off and on the board. The board boots in the serial console. 


## NAND
## eMMC
## USB
