## Welcome in the archboot wiki 📝

### Usage

1. Reboot computer, open Boot Selection Menu and boot on the USB device

2. Select `Boot Arch Linux (x86_64)` on the install menu of Arch Linux

3. Download and run Arch Linux Installer

    * `wget tiny.cc/archboot`
    * `sh archboot`

    | option | argument | available arguments | description |
    |:--------------:|:---------------:|:------------------------------------------:|:-------------------------------------------:|
    | -l, --lang | language | english french german | set installer language |
    | -k, --keyboard | keyboard layout | country code language code keyboard layout | set keyboard layout (run loadkeys on start) |
    | -h, --help | null | null | display help and usage |
    |⚠️ `--lang` sets only installer language *(archboot supports all [languages](https://github.com/grm34/archboot/wiki/Language-code) available in Arch Linux )*.|

### Logs

Take a look in `/var/log/archboot` folder for installation logfiles.

* E.q., `cat /var/log/archboot/archboot*.log`
