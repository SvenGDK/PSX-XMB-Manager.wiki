### (W)NBD
To connect to the NBD server of your PSX you will first need an NBD client and driver on your PC.
- Download the Ceph MSI installer from here: [https://cloudbase.it/ceph-for-windows/](https://cloudbase.it/ceph-for-windows/)
- Install the client and **reboot (required or it won't work)**

Install & Connection Guide: [https://www.youtube.com/watch?v=FuPfzTY-Tps](https://www.youtube.com/watch?v=FuPfzTY-Tps)

### Dokany
This driver is required to mount & modify game partitions on the PSX HDD
- You can get it from here: [https://github.com/dokan-dev/dokany/releases](https://github.com/dokan-dev/dokany/releases)

### Notes
Old builds of PSX XMB Manager v1 - v2.2.1 require [NBD 0.5.0-15 + Dokan Driver 0x190](https://github.com/SvenGDK/PSX-XMB-Manager/releases/download/v2.2.1/NBD.0.5.0-15.+.Dokan.Driver.0x190.7z) (install both and reboot).