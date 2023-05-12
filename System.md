## Enable UART for headless use of Raspberry Pi
In case there is no monitor connected to your Pi...
Mount image or SD Card and  
add _enable_uart=1_ at the end of file _config.txt_ on the **boot** partition.
```bash
sudo nano config.txt
```

## I2C
To set a different I2C baudrate on Raspberry Pi
add the following line to /boot/config.txt:
```
dtparam=i2c_arm_baudrate=400000
```
To get the actual I2C baudrate on Raspberry Pi run...
```
$ sudo echo "ibase=16; $(xxd -ps -u /sys/class/i2c-adapter/i2c-1/of_node/clock-frequency)" | bc
```
```
$ 400000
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

## Kernel building on  PC (cross-compiling)
Install prerequisites
```console
sudo apt install git bc bison flex libssl-dev make libc6-dev libncurses5-dev
```
Prepare to install kernel on a SD card
```console
mkdir mnt
mkdir mnt/fat32
mkdir mnt/ext4
sudo mount /dev/sdb6 mnt/fat32
sudo mount /dev/sdb7 mnt/ext4
```

### 32 bit OS
Cross-compile kernel
```console
sudo apt install crossbuild-essential-armhf
cd linux
KERNEL=kernel7l
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- bcm2711_defconfig
make -j4 ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- zImage modules dtbs
```
Deploy kernel onto SD card
```console
sudo cp mnt/fat32/$KERNEL.img mnt/fat32/$KERNEL-backup.img
sudo cp arch/arm/boot/zImage mnt/fat32/$KERNEL.img
sudo cp arch/arm/boot/dts/*.dtb mnt/fat32/
sudo cp arch/arm/boot/dts/overlays/*.dtb* mnt/fat32/overlays/
sudo cp arch/arm/boot/dts/overlays/README mnt/fat32/overlays/
sudo umount mnt/fat32
sudo umount mnt/ext4
```
### 64 bit OS
Cross-compile kernel
```console
sudo apt install crossbuild-essential-arm64
cd linux
KERNEL=kernel8
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- bcm2711_defconfig
make -j4 ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- Image modules dtbs
```
Deploy kernel onto SD card
```console
sudo cp arch/arm64/boot/Image mnt/fat32/$KERNEL.img
sudo cp arch/arm64/boot/dts/broadcom/*.dtb mnt/fat32/
sudo cp arch/arm64/boot/dts/overlays/*.dtb* mnt/fat32/overlays/
sudo cp arch/arm64/boot/dts/overlays/README mnt/fat32/overlays/
sudo umount mnt/fat32
sudo umount mnt/ext4
```
**Info: Add 'VERBOSE=1' for detailed out put in case of failures.**  

### Device tree overlays
Build device tree overlay:
```
$ dtc -O dtb -o my-device.dtbo my-device-overlay.dts
```
On Raspberry Pi copy the device tree overlay to /boot/overlays/
```
$ sudo cp my-device.dtbo /boot/overlays/
```

