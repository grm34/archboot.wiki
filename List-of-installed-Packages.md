All installed packages are listed here, no more no less.

#### Arch Linux (system_apps)

* Arch Linux: ```base base-devel linux-firmware```

* Kernel: ```linux | linux-hardened | linux-lts | linux-zen```

* Microcode (in case of Intel CPU): ```intel-ucode```

* Network: ```ntp networkmanager wget nmap rp-pppoe dhclient iw wpa_supplicant wireless_tools git```

* Bootloader: ```grub os-prober gptfdisk efibootmgr```

#### Desktop Environment (desktop_apps)

* Gnome: ```gnome gnome-extra```

* Kde: ```plasma kde-applications```

* Lxde: ```lxde```

* Xfce: ```xfce4 xfce4-goodies```

* Deepin: ```deepin deepin-extra```

* Cinnamon: ```cinnamon```

* Budgie: ```budgie-desktop```

* Enlightenment: ```enlightenment```

* Mate: ```mate mate-extra```

* Lxqt: ```lxqt```

____ **Required Packages by Desktop Environment** ____

* Xorg: ```xorg-server```

* Fonts: ```xorg-fonts-type1 ttf-dejavu font-bh-ttf font-bitstream-speedo gsfonts sdl_ttf ttf-bitstream-vera ttf-liberation ttf-freefont ttf-arphic-uming ttf-baekmuk```

* NumLock: ```numlockx```

* Terminal: ```terminator```

#### Display Manager (display_apps)

* Gdm = ```gdm```

* LightDM = ```lightdm```

* Sddm = ```sddm```

* Lxdm = ```lxdm```

* Xdm = ```xdm```

#### VGA Drivers (vga_apps)

* Default Driver: ```xf86-video-vesa```

____ **INTEL Open Source** ____

* Driver: ```xf86-video-intel```

* OpenGL: ```mesa```

* Hardware Acceleration: ```vulkan-intel libva-intel-driver libvdpau-va-gl```

____ **ATi/AMD Open Source** ____

* Driver: ```xf86-video-ati xf86-video-amdgpu```

* OpenGL: ```mesa```

* Hardware Acceleration: ```vulkan-radeon libva-mesa-driver mesa-vdpau```

____ **Nvidia Open Source** ____

* Driver: ```xf86-video-nouveau```

* OpenGL: ```mesa```

* Hardware Acceleration: ```libva-vdpau-driver mesa-vdpau```

____ **Nvidia Proprietary** ____

* Driver: ```nvidia```

* OpenGL: ```nvidia-utils```

* Hardware Acceleration: ```libva-vdpau-driver```

____ **Bumblebee** ____

* Bumblebee with Open Source: ```bumblebee xf86-video-intel xf86-video-nouveau```

* Bumblebee with Proprietary: ```bumblebee xf86-video-intel xf86-video-nvidia```
