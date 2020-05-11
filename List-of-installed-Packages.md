### All installed packages are listed here, no more no less 🧩

### Arch Linux

* Base system: `base`

* Firmware _(optional)_: `linux-firmware`

* Kernel _(optional)_:
  * `linux`
  * `linux-hardened`
  * `linux-lts`
  * `linux-zen`

* Microcode _(matching CPU)_:
  * `intel-ucode`
  * `amd-ucode`

* Base devel _(AUR only)_: `base-devel`

* AUR Helper _(optional)_:
  * `yay`
  * `pamac-aur`
  * `trizen`
  * `pacaur`
  * `pakku`
  * `pikaur`

* Bootloader _(BIOS only)_: `grub` optional: `os-prober`

* Sudo _(grant user)_: `sudo`

* NTFS support _(optional)_: `ntfs-3g`

* Network:
  * `networkmanager wget git net-tools`
  * `dhcpcd iw wpa_supplicant wireless_tools`

### Desktop Environment / Window Manager _(optional)_

* Gnome: `gnome` optional: `gnome-extra`

* Kde: `plasma konsole` optional: `kde-applications`

* Mate: `mate mate-terminal` optional: `mate-extra`

* Xfce: `xfce4` optional: `xfce4-goodies`

* Deepin: `deepin deepin-terminal` optional: `deepin-extra`

* Lxqt: `lxqt` optional: `breeze-icons`

* Cinnamon: `cinnamon gnome-terminal`

* Budgie: `budgie-desktop gnome-terminal`

* Enlightenment: `enlightenment terminology`

* Lxde: `lxde`

* Awesome: `awesome`

* Xmonad: `xmonad xmonad-contrib`

* i3: `i3`

🚨 **Required Packages**

* Xorg _(WM only for xinit)_:
  * `xorg-server`
  * `xorg-xinit`

* NumLock: `numlockx`

* WM Dependencies _(WM only)_: `dmenu xterm`

### Display Manager _(optional)_

* Gdm: `gdm`

* Sddm: `sddm`

* Lxdm: `lxdm`

* Xdm: `xorg-xdm xdm-archlinux`

* LightDM: `lightdm`

  * **Greeter _(optional)_**
  * gtk: `lightdm-gtk-greeter`
  * webkit: `lightdm-webkit2-greeter`
  * pantheon: `lightdm-pantheon-greeter`
  * litarvan: `lightdm-webkit-theme-litarvan`

### GPU Drivers _(optional)_

* Default Driver: `xf86-video-vesa`

📷 **Intel**

* Driver: `xf86-video-intel`

* OpenGL _(optional)_: `mesa vulkan-intel`

* Hardware Acceleration _(optional)_: `libva-intel-driver intel-media-driver`

📷 **ATi/AMD**

* Driver: `xf86-video-ati xf86-video-amdgpu`

* OpenGL _(optional)_: `mesa vulkan-radeon`

* Hardware Acceleration _(optional)_: `libva-mesa-driver mesa-vdpau`

📷 **Nvidia Open Source**

* Driver: `xf86-video-nouveau`

* OpenGL _(optional)_: `mesa`

* Hardware Acceleration _(optional)_: `libva-mesa-driver mesa-vdpau`

📷 **Nvidia Proprietary**

* Driver _(matching kernel)_:
  * `nvidia`
  * `nvidia-lts`
  * `nvidia-dkms`

* Control panel: `nvidia-settings`

* OpenGL _(optional)_: `nvidia-utils`

* Hardware Acceleration _(optional)_: `nvidia-utils`

#### Hardware Acceleration utilities

* VA-API / VDPAU utilities _(optional)_: `libva-utils vdpauinfo`
