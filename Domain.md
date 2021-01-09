## Add system to Active Directory

```bash
pi@raspberry:~ $ sudo apt update
pi@raspberry:~ $ sudo apt -y install realm sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin
pi@raspberry:~ $ sudo realm discover home.net
home.net
  type: kerberos
  realm-name: HOME.NET
  domain-name: home.net
  configured: no
  server-software: active-directory
  client-software: sssd
  required-package: sssd-tools
  required-package: sssd
  required-package: libnss-sss
  required-package: libpam-sss
  required-package: adcli
  required-package: samba-common-bin
pi@raspberry:~ $ sudo realm join home.net -U 'administrator' --install=/' --verbose 
pi@raspberry:~ $ sudo realm permit --realm home.net --all
```
```bash
pi@raspberry:~ $ sudo nano /etc/pam.d/common-session
# add to the end of the file (create home directory automatically at initial login)
session optional        pam_mkhomedir.so skel=/etc/skel umask=077
```

```bash
pi@raspberry:~ $ sudo nano /etc/sssd/sssd.conf
# line 16: change
use_fully_qualified_names = False

pi@raspberry:~ $ sudo systemctl restart sssd

pi@raspberry:~ $ id Administrator
```