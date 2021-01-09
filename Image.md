## Mount Image
```bash
pi@raspberry:~ $ fdisk -l 2019-09-26-raspbian-buster-full.img

Device                               Boot  Start      End  Sectors  Size Id Type
2019-09-26-raspbian-buster-full.img1        8192   532479   524288  256M  c W95 FAT32 (LBA)
2019-09-26-raspbian-buster-full.img2      532480 13303807 12771328  6.1G 83 Linux
```
* 1st (boot) partition 512 * 8192 = 4194304
* 2nd (root) partition 512 * 532480 = 272629760
```bash
pi@raspberry:~ $ sudo mkdir /mnt/img1
pi@raspberry:~ $ sudo mkdir /mnt/img2
pi@raspberry:~ $ sudo mount -v -o offset=4194304 -t vfat 2019-09-26-raspbian-buster-full.img /mnt/img1
pi@raspberry:~ $ sudo mount -v -o offset=272629760 -t ext4 2019-09-26-raspbian-buster-full.img /mnt/img2
```