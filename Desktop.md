## Setup XFCE4 on Raspberry Pi
To be able to use network (LAN/WIFI) and bluetooth on the XFCE4 desktop, the network-manager-gnome and blueman are needed.
To make them work and to see the icons on the menu disable the client dhcp (dhcpcd).
```bash
pi@raspberry:~ $ sudo apt update && sudo apt -y upgrade
pi@raspberry:~ $ sudo apt remove lx*
pi@raspberry:~ $ sudo apt -y install xfce4 xfce4-goodies network-manager-gnome blueman menulibre
pi@raspberry:~ $ sudo systemctl disable dhcpcd
```
Additionally I need the following tools:
```bash
pi@raspberry:~ $ sudo apt -y install gddrescue gparted
```
A speedy remote desktop client (NX uses SSH):
```bash
sudo apt-get -y install x2goclient
```
and its server:
```bash
sudo apt-get -y install x2goserver x2goserver-xsession
```