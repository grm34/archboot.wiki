### Start archboot
Welcome in archboot, please enter **yes** to start downloading sources!
[![01_sources.png](https://www.archboot.org/wiki/01_sources.png)](https://www.archboot.org/wiki/01_sources.png)

### Language
Enter the language code of your choice, full list is available [here](https://github.com/grm34/archboot/wiki/Language-code), example for french type `fr_FR`:
[![02_language.png](https://www.archboot.org/wiki/02_language.png)](https://www.archboot.org/wiki/02_language.png)

### TimeZone
Since **v2.8.4** timezone is auto detected according to user's IP, only will be prompted if error returned.

Enter the region code (timezone) of your choice, full list is available [here](https://github.com/grm34/archboot/wiki/TimeZone-code), for example to set timezone in UTC+1 type `Europe/Paris`:
[![03_timezone.png](https://www.archboot.org/wiki/03_timezone.png)](https://www.archboot.org/wiki/03_timezone.png)

### Hostname
Enter hostname (computer name) of your choice, for example type `my_computer`:
[![04_hostname.png](https://www.archboot.org/wiki/04_hostname.png)](https://www.archboot.org/wiki/04_hostname.png)

### Root
Enter a secure password for the administrator (**root**), it's normal that nothing shows up typing password, for security reasons there is no feedback of passwords given in linux terminal:
[![05_root.png](https://www.archboot.org/wiki/05_root.png)](https://www.archboot.org/wiki/05_root.png)

### User
Enter username of your choice and choose if you want to give him full power(granted ALL to sudoers and added to all groups):
[![06_user.png](https://www.archboot.org/wiki/06_user.png)](https://www.archboot.org/wiki/06_user.png)

### Desktop Environment
If you want to install a desktop environment, you can select here the one you like:
[![07_desktop.png](https://www.archboot.org/wiki/07_desktop.png)](https://www.archboot.org/wiki/07_desktop.png)

### Display Manager
In case of desktop environment, you can use the display manager of your choice instead of the default desktop one:
[![08_display.png](https://www.archboot.org/wiki/08_display.png)](https://www.archboot.org/wiki/08_display.png)

### VGA Driver
In case of desktop environment, archboot will scan your VGA Controller(s) and purposed you to install proprietary or open source drivers:
[![09_vga.png](https://www.archboot.org/wiki/09_vga.png)](https://www.archboot.org/wiki/09_vga.png)
**Note:** Since **v2.8.6** user is able to use **modsetting**, in this case **no driver will be installed**.

### HDD Dedicated
Enter the HDD where you want to install Arch Linux, example for /dev/sda enter `sda`:
[![10_disk.png](https://www.archboot.org/wiki/10_disk.png)](https://www.archboot.org/wiki/10_disk.png)
**Warning:** Since **v2.8.1** "Do you wish to install Arch Linux on a dedicated disk?" will be prompted.
Enter NO only if **partitions properly created and formated**.
Take a look at [Custom partitioning](https://github.com/grm34/archboot/wiki/Custom-Partitioning) for more information.
**This option will skip format and partitions process**.

### Format
Format the HDD. **Warning:** this will format the entire drive, **all data will be lost**:
[![11_format.png](https://www.archboot.org/wiki/11_format.png)](https://www.archboot.org/wiki/11_format.png)
**Note:** skipped if custom partitioning.

### Partitions
Enter the desired size of required partitions, more information on partitioning is available [here](https://wiki.archlinux.org/index.php/partitioning):
[![12_partitions.png](https://www.archboot.org/wiki/12_partitions.png)](https://www.archboot.org/wiki/12_partitions.png)
**Note:** if custom partitioning only mountpoints will be prompted.

### Mount
You are done! Partitions are mounted and swap activated, you can run the installation:
[![13_mount.png](https://www.archboot.org/wiki/13_mount.png)](https://www.archboot.org/wiki/13_mount.png)

Telegram chat: t.me/archboot - Have fun, take care and give a star!

