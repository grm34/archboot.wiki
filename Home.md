## Welcome in the archboot wiki 📝

### Usage

**1.** Reboot computer, open Boot Selection Menu and boot on the USB device

**2.** Select `Boot Arch Linux (x86_64)` on the install menu of Arch Linux

> *Use* `loadkeys` *to set keyboard layout if needed. E.q., for* `azerty` *run `loqdkeys fr`*

**3.** Download and run Arch Linux Installer:

* *`wget tiny.cc/archboot`*
* *`sh archboot`*

* Options:
  * To run it in your language append *`--lang`* or *`-l <language>`*
  * To list available languages or to view help run *`sh archboot --help`*
  * To run `loadkeys` on start append *`--keyboard`* or *`-k <language code>`*
  * E.q., *`sh archboot --lang french --keyboard fr`*
  * ⚠️ `--lang` sets only installer language *(all [languages](https://github.com/grm34/archboot/wiki/Language-code) are supported for Arch Linux)*.

## Logs

Take a look in `/var/log/archboot` folder for installation logfiles.

* E.q., *`cat /var/log/archboot/archboot*.log`*

## Official Documentation

* [Arch Linux Installation Guide](https://wiki.archlinux.org/index.php/Installation_guide)
* [USB Flash Installation Media](https://wiki.archlinux.org/index.php/USB_flash_installation_media)
* [Arch Linux Applications](https://wiki.archlinux.org/index.php/List_of_applications)

