### All installed packages are listed here, no more no less.

### Arch Linux

* Base system: *`base`*

* Firmware *(optional)*: *`linux-firmware`*

* Kernel *(optional)*:
  * *`linux`*
  * *`linux-hardened`*
  * *`linux-lts`*
  * *`linux-zen`*

* Microcode *(matching CPU)*:
  * *`intel-ucode`*
  * *`amd-ucode`*

* Base devel *(AUR only)*: *`base-devel`*

* AUR Helper *(optional)*:
  * *`yay`*
  * *`pamac-aur`*
  * *`trizen`*

* Bootloader *(BIOS only)*: *`grub` optional: `os-prober`*

* Sudo *(grant user)*: *`sudo`*

* NTFS support *(optional)*: *`ntfs-3g`*

* Network:
  * *`networkmanager wget git net-tools`*
  * *`dhcpcd iw wpa_supplicant wireless_tools`*

### Desktop Environment / Window Manager *(optional)*

* Gnome: *`gnome` optional: `gnome-extra`*

* Kde: *`plasma konsole` optional: `kde-applications`*

* Mate: *`mate mate-terminal` optional: `mate-extra`*

* Xfce: *`xfce4` optional: `xfce4-goodies`*

* Deepin: *`deepin deepin-terminal` optional: `deepin-extra`*

* Lxqt: *`lxqt` optional: `breeze-icons`*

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
  * webkit: *`lightdm-webkit2-greeter`*
  * pantheon: *`lightdm-pantheon-greeter`*
  * litarvan: *`lightdm-webkit-theme-litarvan`*

### GPU Drivers *(optional)*

* Default Driver: *`xf86-video-vesa`*

🚨 **Intel** 🚨

* Driver: *`xf86-video-intel`*

* OpenGL *(optional)*: *`mesa vulkan-intel`*

* Hardware Acceleration *(optional)*: *`libva-intel-driver intel-media-driver`*

🚨 **ATi/AMD** 🚨

* Driver: *`xf86-video-ati xf86-video-amdgpu`*

* OpenGL *(optional)*: *`mesa vulkan-radeon`*

* Hardware Acceleration *(optional)*: *`mesa-vdpau libva-mesa-driver`*

🚨 **Nvidia Open Source** 🚨

* Driver: *`xf86-video-nouveau`*

* OpenGL *(optional)*: *`mesa`*

* Hardware Acceleration *(optional)*: *`mesa-vdpau libva-vdpau-driver`*

🚨 **Nvidia Proprietary** 🚨

* Driver *(matching kernel)*:
  * *`nvidia`*
  * *`nvidia-lts`*
  * *`nvidia-dkms`*

* Control panel: *`nvidia-settings`*

* OpenGL *(optional)*: *`nvidia-utils`*

* Hardware Acceleration *(optional)*: *`libva-vdpau-driver`*
