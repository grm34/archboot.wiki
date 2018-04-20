#### Arch Linux (system apps)
```
# Arch Linux = base base-devel

# Microcode (in case of Intel CPU) = intel-ucode

# Network = ntp networkmanager wget nmap rp-pppoe dhclient iw wpa_supplicant wireless_tools git

# Bootloader = grub os-prober gptfdisk efibootmgr

# Arch User Repository (in case of AUR support) = yaourt customizepkg
```

#### Desktop Environment (desktop apps)
```
# Gnome = gnome gnome-extra

# Kde = plasma kde-applications

# Lxde = lxde

# Xfce = xfce4 xfce4-goodies

# Deepin = deepin deepin-extra

# Cinnamon = cinnamon

# Budgie = budgie-desktop

# Enlightenment = enlightenment

# Mate = mate mate-extra

# Lxqt = lxqt


____ Required Packages ____

# Xorg = xorg-server

# Fonts = xorg-fonts-type1 ttf-dejavu artwiz-fonts font-bh-ttf font-bitstream-speedo gsfonts sdl_ttf ttf-bitstream-vera ttf-cheapskate ttf-liberation ttf-freefont ttf-arphic-uming ttf-baekmuk

# NumLock = numlockx

# Terminal = terminator
````

#### Display Manager (display apps)
````
# Gdm = gdm

# LightDM = lightdm

# Sddm = sddm

# Lxdm = lxdm

# Xdm = xdm
````

#### VGA Drivers (vga apps)
```
# Default Driver = xf86-video-vesa


____ INTEL Open Source ____

# Driver = xf86-video-intel

# OpenGL x64 = mesa

# OpenGL x86 (in case of Multilib support) = lib32-mesa

# Hardware Acceleration = vulkan-intel libva-intel-driver libvdpau-va-gl


____ ATi/AMD Open Source ____

# Driver = xf86-video-ati xf86-video-amdgpu

# OpenGL x64 = mesa

# OpenGL x86 (in case of Multilib support) = lib32-mesa

# Hardware Acceleration = vulkan-radeon libva-mesa-driver mesa-vdpau


____ Nvidia Open Source ____

# Driver = xf86-video-nouveau

# OpenGL x64 = mesa

# OpenGL x86 (in case of Multilib support) = lib32-mesa

# Hardware Acceleration = libva-vdpau-driver mesa-vdpau


____ Nvidia Proprietary ____

# Driver = xf86-video-nvidia

# OpenGL x64 = nvidia-utils

# OpenGL x86 (in case of Multilib support) = lib32-nvidia-utils

# Hardware Acceleration = libva-vdpau-driver


____ Bumblebee ____

# Bumblebee with Open Source = bumblebee xf86-video-intel xf86-video-nouveau

# Bumblebee with Proprietary = bumblebee xf86-video-intel xf86-video-nvidia