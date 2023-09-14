# Building the kernel

Petalinux 2022.2 was used.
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
