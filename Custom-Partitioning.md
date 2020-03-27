If your plan is to install Arch Linux on more than one disk or if you don't want to format an entire drive, you have to select **NO** at **Do you wish to install Arch Linux on a dedicated disk?** wich will just ask for mountpoints. This option requires you to **create and format partitions before running archboot.** Four partitions required by archboot (**boot, swap, system, home**). Do not forget, **UEFI boot requires fat32** filesystem.

     Required partitions:

     SYSTEM......: /mnt
     BOOT........: /mnt/boot
     SWAP........: no mount point
     HOME........: /mnt/home