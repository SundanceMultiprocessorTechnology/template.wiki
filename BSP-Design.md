The BSP design is based on Xilinx Design Flow

# Vivado
The firmware was built with Vivado 2022.2.
## Block design
![image](https://github.com/SundanceMultiprocessorTechnology/template/assets/20087333/2d93f691-d873-491e-abba-0adf45ca88a7)
## PS interfaces
| Interface      | Note |
| -------------- | ---- |
| GPIO           |      |
| QSPI           |      |
| GEM            | EMIO |
| USB            |      |
| SD             |      |
| NAND           |      |
| SPI            |      |
| CAN            | MIO  |
| I2C            |      |
| UART           | MIO  |
| DDR controller |      |
| PCIe           |      |
| SATA           |      |
| Display Port   |      | 

## PL interfaces
| Interface      | Note |
| -------------- | ---- |
| AXI GPIO       |      |
| Uartlite       |      |

## Constraints
The constraint files are located here: 
_<project_folder>/BSP/2022.2/firmware/*.xdc_ 
```
MGT clocks
set_property PACKAGE_PIN Y5 [get_ports gtrefclk_in_0_clk_n]
set_property PACKAGE_PIN Y6 [get_ports gtrefclk_in_0_clk_p]

set_property PACKAGE_PIN v5 [get_ports gtrefclk_in_1_clk_n]
set_property PACKAGE_PIN v6 [get_ports gtrefclk_in_1_clk_p]

create_clock -name gtrefclk_in_0_clk -period 6.4 [get_ports gtrefclk_in_0_clk_p]
create_clock -name gtrefclk_in_1_clk -period 6.4 [get_ports gtrefclk_in_1_clk_p]
```

## Rebuild the vivado design
1. Open _Vivado_
2. Create a new project: _File_-> _Project_-> _New_
3. In _Default Part_ -> _Boards_ tab -> _Vendor_: sundance.com, select you board
4. Create a block design: _Flow Navigator_ -> _IP INTEGRATOR_ -> _Create Block Design_
5. Click "**+**" and add the PS (Zynq Ultrascale+ MPSoc)
6. Click _Run Block Automation_ so the board preset are applied
7. In _Sources_, right click the bd file and select _Create HDL Wrapper ..._
8. Add constraints: _<project_folder>/BSP/2022.2/firmware/*.xdc_ 
9. Build the bitstream: _Flow Navigator_ -> _PROGRAM AND DEBUG_ -> _Generate Bitstream_
10. Create hardware description file *.xsa: _File_ -> _Export_ -> _Export Hardware ..._
<br>
<br>

# Vitis
Baremetal software were built with Vitis 2022.2.

## FSBL
Add in _xfsbl_board.c_ -> _XFsbl_BoardInit_
```
// Program the clock generator
```

## PMUFW
Xilinx default PMU firmware

## Making the BOOT.bin
1. In Vitis go to 
*Xilinx -> Create Boot Image -> Zynq and Zynq Ultrascale*
2. Select *Import from existing BIF file*
3. Browse to *<project_folder>/BSP/2022.2/boot/output.bif*
4. Select *Create Image*
<br>
<br>

# Petalinux
The kernel was built with Petalinux 2022.2.
## Create the petalinux project
```
> petalinux-create --name plnx --type project --template zynqMP
```

## Configure the petalinux project
```
> petalinux-config --get-hw-description *.xsa
> petalinux-config
```

## Kernel configuration
Copy the following in _<your_project>\project-spec\meta-user\recipes-kernel\linux\linux-xlnx\bsp.cfg_ 
```
CONFIG_UIO=y
CONFIG_SFP=y
```

alterntively select the kernel driver in the GUI
```
> petalinux-config -c kernel
```

## Kernel patches
Add the following in _<your_project>\project-spec\meta-user\recipes-kernel\linux\linux-xlnx_%.bbappend_ 
```
FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:"

SRC_URI:append = " file://bsp.cfg"
KERNEL_FEATURES:append = " bsp.cfg"

SRC_URI += "file://mypatch.patch \
            "
```

## Rootfs configuration
```
> petalinux-config -c rootfs
```

## U-boot configuration
```
> petalinux-config -c u-boot
```

## Device tree
Copy the following in _<your_project>\project-spec\meta-user\recipes-bsp\device-tree\files\system-user.dtsi_
```
/include/ "system-conf.dtsi"
/ {
};
```

## Rebuild the petalinux project
```
> petalinux-build
```
<br>
<br>

# Additional software
Program clock generator
