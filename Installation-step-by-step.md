## Download sources
Welcome in **archboot**! please enter **yes** to start downloading sources
[![01_sources.png](https://www.archboot.org/wiki/01_sources.png)](https://www.archboot.org/wiki/01_sources.png)

## Set your language
Enter the language code of your choice *(e.g., for **french** enter `fr_FR`)*
[![02_language.png](https://www.archboot.org/wiki/02_language.png)](https://www.archboot.org/wiki/02_language.png)

## Set your timezone
Enter timezone code of your choice *(e.g., for **UTC+1** enter `Europe/Paris`)*
[![03_timezone.png](https://www.archboot.org/wiki/03_timezone.png)](https://www.archboot.org/wiki/03_timezone.png)
**Note:** since **v2.8.4** timezone is auto detected according to your IP.

## Set your hostname
Enter computer hostname of your choice *(e.g., `my_favorite_computer`)*
[![04_hostname.png](https://www.archboot.org/wiki/04_hostname.png)](https://www.archboot.org/wiki/04_hostname.png)

## Set root password
Enter a secure password for the system administrator *(it's normal that nothing shows up typing password, for security reasons there is no feedback of passwords given in linux terminal)*
[![05_root.png](https://www.archboot.org/wiki/05_root.png)](https://www.archboot.org/wiki/05_root.png)

## Set one user
Enter the username of your choice and let archboot know if you want or not to give this user full rights *(in this case user will be enabled in sudoers and will be added to all groups)*
[![06_user.png](https://www.archboot.org/wiki/06_user.png)](https://www.archboot.org/wiki/06_user.png)

## Select one desktop environment if you want to
If you want to install a desktop environment, you can select here the one you like
[![07_desktop.png](https://www.archboot.org/wiki/07_desktop.png)](https://www.archboot.org/wiki/07_desktop.png)

## Select one display manager
In case of desktop environment, you can use the display manager of your choice
[![08_display.png](https://www.archboot.org/wiki/08_display.png)](https://www.archboot.org/wiki/08_display.png)

## VGA Driver - modsetting, opensource or proprietary?
In case of desktop environment, you will be able to install proprietary or opensource drivers
[![09_vga.png](https://www.archboot.org/wiki/09_vga.png)](https://www.archboot.org/wiki/09_vga.png)
**Note:** since **v2.8.6** you are able to use **kernel mode setting**, in this case **no driver will be installed**.

## Set the disk to use
Enter the HDD where you want to install Arch Linux *(e.g., for **/dev/sda** enter `sda`)*
[![10_disk.png](https://www.archboot.org/wiki/10_disk.png)](https://www.archboot.org/wiki/10_disk.png)
**Warning:** since **v2.8.1** *"Do you wish to install Arch Linux on a dedicated disk?"* will be prompted.
Enter NO only if partitions properly created and formated.
More information is available [here](https://github.com/grm34/archboot/wiki/Custom-Partitioning).
**This option will skip format and partitions process**.

## Format the disk
**Warning:** this will format the entire drive, **all data will be lost**
[![11_format.png](https://www.archboot.org/wiki/11_format.png)](https://www.archboot.org/wiki/11_format.png)
**Note:** skipped if custom partitioning.

## Partitioning
Enter the desired size of required partitions, more information on partitioning is available [here](https://wiki.archlinux.org/index.php/partitioning)
[![12_partitions.png](https://www.archboot.org/wiki/12_partitions.png)](https://www.archboot.org/wiki/12_partitions.png)
**Note:** if custom partitioning, only mountpoints (e.g., sda1, nvme0n4) will be prompted.

## Mounting
You are done! Partitions are mounted and swap activated, you can run the installation
[![13_mount.png](https://www.archboot.org/wiki/13_mount.png)](https://www.archboot.org/wiki/13_mount.png)

**Telegram chat: [t.me/archboot](t.me/archboot) - Have fun, take care and give a star!**
