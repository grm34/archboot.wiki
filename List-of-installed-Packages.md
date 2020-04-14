All installed packages are listed here, no more no less.

### Arch Linux

* Base system: *`base base-devel linux-firmware`*

* Kernel *(optional)*:
  * *`linux`*
  * *`linux-hardened`*
  * *`linux-lts`*
  * *`linux-zen`*

* Microcode:
  * *`intel-ucode`*
  * *`amd-ucode`*

* AUR Helper *(optional)*: *`yay`*

* Network:
  * *`ntp networkmanager wget nmap dhclient git`*
  * *`iw rp-pppoe wpa_supplicant wireless_tools`*

* Reflector: *`reflector`*

* Bootloader *(BIOS only)*: *`grub os-prober`*

### Desktop Environment *(optional)*

* Gnome: *`gnome gnome-extra`*

* Kde: *`plasma kde-applications`*

* Lxde: *`lxde`*

* Xfce: *`xfce4 xfce4-goodies`*

* Deepin: *`deepin deepin-extra`*

* Cinnamon: *`cinnamon`*

* Budgie: *`budgie-desktop`*

* Enlightenment: *`enlightenment`*

* Mate: *`mate mate-extra`*

* Lxqt: *`lxqt`*

*____ **Required Packages** ____*

* Xorg: *`xorg-server`*

* Fonts: *`xorg-fonts-type1 ttf-dejavu font-bh-ttf font-bitstream-speedo gsfonts sdl_ttf ttf-bitstream-vera ttf-liberation ttf-freefont ttf-arphic-uming ttf-baekmuk`*

* NumLock: *`numlockx`*

* Terminal: *`terminator`*

### Display Manager *(optional)*

* Gdm = *`gdm`*

* LightDM = *`lightdm`*

* Sddm = *`sddm`*

* Lxdm = *`lxdm`*

* Xdm = *`xdm`*

### VGA Drivers *(optional)*

* Default Driver: *`xf86-video-vesa`*

*____ **INTEL** ____*

* Driver: *`xf86-video-intel`*

* OpenGL: *`mesa`*

* Hardware Acceleration: *`vulkan-intel libva-intel-driver libvdpau-va-gl`*

*____ **ATi/AMD** ____*

* Driver: *`xf86-video-ati xf86-video-amdgpu`*

* OpenGL: *`mesa`*

* Hardware Acceleration: *`vulkan-radeon libva-mesa-driver mesa-vdpau`*

*____ **Nvidia Open Source** ____*

* Driver: *`xf86-video-nouveau`*

* OpenGL: *`mesa`*

* Hardware Acceleration: *`libva-vdpau-driver mesa-vdpau`*

*____ **Nvidia Proprietary** ____*

* Driver (matching kernel):
  * *`nvidia`*
  * *`nvidia-lts`*
  * *`nvidia-dkms`*

* Control panel: *`nvidia-settings`*

* OpenGL: *`nvidia-utils`*

* Hardware Acceleration: *`libva-vdpau-driver`*
