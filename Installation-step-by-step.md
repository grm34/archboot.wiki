### Start archboot
Welcome in archboot! Please enter `y` to start downloading sources:
[![01_sources.png](https://www.archboot.org/wiki/01_sources.png)](https://www.archboot.org/wiki/01_sources.png)

<a href="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/01_sources.png">
  <img src="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/01_sources.png">
</a>

### Language
Enter the language code of your choice, full list is available [here](https://github.com/grm34/archboot/wiki/Language-code), example for french type `fr_FR`:
<a href="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/02_language.png">
  <img src="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/02_language.png">
</a>

### TimeZone
Since **v2.8.4** timezone is auto detected according to user's IP, only will be prompted if error returned.

Enter the region code (timezone) of your choice, full list is available [here](https://github.com/grm34/archboot/wiki/TimeZone-code), for example to set timezone in UTC+1 type `Europe/Paris`:
<a href="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/03_timezone.png">
  <img src="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/03_timezone.png">
</a>

### Hostname
Enter hostname (computer name) of your choice, for example type `my_computer`:
<a href="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/04_hostname.png">
  <img src="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/04_hostname.png">
</a>

### Root
Enter a secure password for the administrator (**root**), it's normal that nothing shows up typing password, for security reasons there is no feedback of passwords given in linux terminal:
<a href="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/05_root.png">
  <img src="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/05_root.png">
</a>

### User
Enter username of your choice and choose if you want to give him full power(granted ALL to sudoers and to all groups):
<a href="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/06_user.png">
  <img src="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/06_user.png">
</a>

### Desktop Environment
If you want to install a desktop environment, you can select here the one you like:
<a href="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/09_desktop.png">
  <img src="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/09_desktop.png">
</a>

### Display Manager
In case of desktop environment, you can use the display manager of your choice instead of the default desktop one:
<a href="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/10_display.png">
  <img src="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/10_display.png">
</a>

### VGA Controller
In case of desktop environment, archboot will scan your VGA Controllers and purposed you to install proprietary drivers instead of open source. In case of dual controller (Nvidia+Intel) [Bumblebee](https://wiki.archlinux.org/index.php/bumblebee) support is available:
<a href="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/11_vga.png">
  <img src="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/11_vga.png">
</a>

### HDD Dedicated
**WARNING!** Since **v2.8.1** "Do you wish to install Arch Linux on a dedicated disk?" will be prompted.
**Enter NO only if partitions properly created and formated**.
Take a look at [Custom partitioning](https://github.com/grm34/archboot/wiki/Custom-Partitioning) for more information.
**This option will skip format and partitions process**.

Enter the HDD where you want to install Arch Linux, example for /dev/sda enter `sda`:
<a href="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/12_disk.png">
  <img src="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/12_disk.png">
</a>

### Format
Format the HDD. **WARNING this will format the entire drive, all data will be lost**:
<a href="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/13_format.png">
  <img src="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/13_format.png">
</a>

### Partitions
Enter the desired size of required partitions, more information on partitioning is available [here](https://wiki.archlinux.org/index.php/partitioning):
<a href="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/14_partitions.png">
  <img src="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/14_partitions.png">
</a>

### Mount
You are done! Partitions are mounted and swap activated, you can run the installation:
<a href="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/15_mount&start.png">
  <img src="https://raw.githubusercontent.com/grm34/archboot/gh-pages/wiki/15_mount&start.png">
</a>
