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