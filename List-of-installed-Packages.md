All installed packages are listed here, no more no less.

### Arch Linux

* Base system: *`base linux-firmware sudo`*

* Base devel *(optional)*: *`base-devel`*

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
  * *`pamac-aur`*
  * *`trizen`*

* Network:
  * *`networkmanager wget git net-tools`*
  * *` dhcpcd iw wpa_supplicant wireless_tools`*

* Ntp *(optional)*: *`ntp`*

* Bootloader *(BIOS only)*: *`grub os-prober`*

### Desktop Environment / Window Manager *(optional)*

* Gnome: *`gnome`*

* Gnome extras *(optional)*: *`gnome-extra`*

* Kde: *`plasma konsole`*

* kde extras *(optional)*: *`kde-applications`*

* Mate: *`mate mate-terminal`*

* Mate extras *(optional)*: *`mate-extra`*

* Xfce: *`xfce4`*

* Xfce extras *(optional)*: *`xfce4-goodies`*

* Deepin: *`deepin deepin-terminal`*

* Deepin extras *(optional)*: *`deepin-extra`*

* Lxqt: *`lxqt`*

* lxqt extras *(optional)*: *`breeze-icons`*

* Cinnamon: *`cinnamon gnome-terminal`*

* Budgie: *`budgie-desktop gnome-terminal`*

* Enlightenment: *`enlightenment terminology`*

* Lxde: *`lxde`*

* Awesome: *`awesome`*

* Xmonad: *`xmonad xmonad-contrib`*

* i3: *`i3`*

🚨 **Required Packages** 🚨

* Xorg *(WM only for xinit)*:
  * *`xorg-server`*
  * *`xorg-xinit`*

* NumLock: *`numlockx`*

* WM Dependencies *(WM only)*: *`"dmenu xterm"`*

### Display Manager *(optional)*

* Gdm: *`gdm`*

* Sddm: *`sddm`*

* Lxdm: *`lxdm`*

* Xdm: *`xorg-xdm xdm-archlinux`*

* LightDM: *`lightdm`*

  * Greeter *(optional)*
  * gtk: *`lightdm-gtk-greeter`*
  * pantheon: *`lightdm-pantheon-greeter`*
  * webkit: *`lightdm-webkit2-greeter`*
  * litarvan: *`lightdm-webkit-theme-litarvan`*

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
