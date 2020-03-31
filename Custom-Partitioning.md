If your plan is to install Arch Linux on more than one disk or if you don't want to format an entire drive, you have to select **NO** at **Do you wish to install Arch Linux on a dedicated disk?** wich will just ask for drive id. This option requires you to **create and format partitions before running archboot.** Do not forget, **UEFI boot requires fat32** filesystem.
```
Recommended partitions:

SYSTEM......: /mnt
BOOT........: /mnt/boot
SWAP........: no mountpoint
HOME........: /mnt/home

Required partitions:

SYSTEM......: /mnt
BOOT........: /mnt/boot
```
More information on partitioning is available [here](https://wiki.archlinux.org/index.php/Partitioning).