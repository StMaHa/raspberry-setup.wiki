## Enable UART for headless use of Raspberry Pi
In case there is no monitor connected to your Pi...
Mount image or SD Card and  
add _enable_uart=1_ at the end of file _config.txt_ on the **boot** partition.
```bash
sudo nano config.txt
```

## Isolation of CPU cores
> Core 1 = 0  
> Core 2 = 1  
> Core 3 = 2  
> Core 4 = 3 

Adding '_isolcpus=2,3_' to '_/boot/cmdline.txt_' will isolate core 3 and 4.  
To verify call:  
* cat /sys/devices/system/cpu/isolated  _# will show isolated cpus_
* htop  _# will show two lazy cpus_

## Kernel building on Raspberry Pi 4
```console
sudo apt install git bc bison flex libssl-dev make

git clone --depth=1 --branch <branch> https://github.com/raspberrypi/linux
```
### 32 bit OS
```console
cd linux
KERNEL=kernel7l
make bcm2711_defconfig
make -j4 zImage modules dtbs
sudo make modules_install
sudo cp arch/arm/boot/dts/*.dtb /boot/
sudo cp arch/arm/boot/dts/overlays/*.dtb* /boot/overlays/
sudo cp arch/arm/boot/dts/overlays/README /boot/overlays/
sudo cp arch/arm/boot/zImage /boot/$KERNEL.img
```

### 64 bit OS
```console
cd linux
KERNEL=kernel8
make bcm2711_defconfig
make -j4 Image modules dtbs
sudo make modules_install
sudo cp arch/arm64/boot/dts/broadcom/*.dtb /boot/
sudo cp arch/arm64/boot/dts/overlays/*.dtb* /boot/overlays/
sudo cp arch/arm64/boot/dts/overlays/README /boot/overlays/
sudo cp arch/arm64/boot/Image /boot/$KERNEL.img
```

**Info: Add 'VERBOSE=1' for detailed out put in case of failures.**  