The BSP design is based on Xilinx Design Flow

## Vivado
The firmware was built with Vivado 2022.2.
### Block design
![image](https://github.com/SundanceMultiprocessorTechnology/template/assets/20087333/2d93f691-d873-491e-abba-0adf45ca88a7)
### Rebuild the vivado design
1. Open _Vivado_
2. Create a new project: _File_-> _Project_-> _New_
3. In _Default Part_, _Boards_ tab, _Vendor_: sundance.com, select you board
4. Create a block design: _Flow Navigator_ -> _IP INTEGRATOR_ -> _Create Block Design_
5. Click "+" and add the PS (Zynq Ultrascale+ MPSoc)
6. Click _Run Block Automation_ so the board preset are applied
7. In _Sources_, right click the bd file and select _Create HDL Wrapper ..._
8. Build the bitstream: _Flow Navigator_ -> _PROGRAM AND DEBUG_ -> _Generate Bitstream_
9. Create hardware description file *.xsa: _File_ -> _Export_ -> _Export Hardware ..._
<br>
<br>

## Vitis
Baremetal software were built with Vitis 2022.2.
<br>
<br>

## Petalinux
The kernel was built with Petalinux 2022.2.
### Rebuild the kernel
```
petalinux-create --name plnx --type project --template zynqMP
petalinux-config --get-hw-description *.xsa
```

### Device tree
Copy the following in _<your_project>\project-spec\meta-user\recipes-bsp\device-tree\files\system-user.dtsi_
```
/include/ "system-conf.dtsi"
/ {
};
```

### Kernel configuration
Copy the following in _<your_project>\project-spec\meta-user\recipes-kernel\linux\linux-xlnx\bsp.cfg_ 
```
CONFIG_UIO=y
CONFIG_SFP=y
```

### Kernel patches
```
petalinux-build
```