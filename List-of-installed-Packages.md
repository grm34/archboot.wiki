All installed packages are listed here, no more no less.

### Arch Linux

* Base system: *`base base-devel linux-firmware`*

* Kernel *(optional)*:
  * *`linux`*
  * *`linux-hardened`*
  * *`linux-lts`*
  * *`linux-zen`*

* Microcode *(matching CPU)*:
  * *`intel-ucode`*
  * *`amd-ucode`*

* AUR Helper *(optional)*:
  * *`yay`*
  * *`trizen`*

* Network:
  * *`networkmanager ntp wget git net-tools`*
  * *` dhcpcd iw wpa_supplicant wireless_tools`*

* Bootloader *(BIOS only)*: *`grub os-prober`*

### Desktop Environment / Window Manager *(optional)*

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

* Awesome: *`awesome`*

* i3: *`i3-wm xterm`*

* Xmonad: *`xmonad xmonad-contrib`*

* Bspwm: *`bspwm`*

* Herbstluftwm: *`herbstluftwm`*

🚨 **Required Packages** 🚨

* Xorg:
  * *`xorg-server`*
  * *`xorg-xinit`* *(WM only)*
  * *`xinit-xsession`* *(WM only)*

* NumLock: *`numlockx`*

* Session *(WM only)*:

### Display Manager *(optional)*

* Gdm: *`gdm`*

* LightDM: *`lightdm`*

* Sddm: *`sddm`*

* Lxdm: *`lxdm`*

* Xdm: *`xdm`*

### GPU Drivers *(optional)*

* Default Driver: *`xf86-video-vesa`*

🚨 **Intel** 🚨

* Driver: *`xf86-video-intel`*

* OpenGL: *`mesa`*

* Hardware Acceleration: *`vulkan-intel libva-intel-driver libvdpau-va-gl`*

🚨 **ATi/AMD** 🚨

* Driver: *`xf86-video-ati xf86-video-amdgpu`*

* OpenGL: *`mesa`*

* Hardware Acceleration: *`vulkan-radeon libva-mesa-driver mesa-vdpau`*

🚨 **Nvidia Open Source** 🚨

* Driver: *`xf86-video-nouveau`*

* OpenGL: *`mesa`*

* Hardware Acceleration: *`libva-vdpau-driver mesa-vdpau`*

🚨 **Nvidia Proprietary** 🚨

* Driver *(matching kernel)*:
  * *`nvidia`*
  * *`nvidia-lts`*
  * *`nvidia-dkms`*

* Control panel: *`nvidia-settings`*

* OpenGL: *`nvidia-utils`*

* Hardware Acceleration: *`libva-vdpau-driver`*
