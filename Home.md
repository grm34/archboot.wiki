## Welcome in the archboot wiki 📝

### Usage

1. Reboot computer, open Boot Selection Menu and boot on the USB device

2. Select `Boot Arch Linux (x86_64)` on the install menu of Arch Linux

3. Download Arch Linux installer **`wget tiny.cc/archboot`**

    > Use `loadkeys` to set keyboard layout if needed. E.q., for `azerty` run **`loqdkeys fr`**

4. Run Arch Linux installer **`sh archboot`**

| option | argument | description | example |
|:--------------:|:---------------:|:----------------------:|:---------------------:|
|**`-l`**, **`--lang`**|`language`|set installer language|**`sh archboot -l french`**|
|**`-k`**, **`--keyboard`**|`keyboard layout`|run loadkeys on start|**`sh archboot -k azerty`**|
|**`-h`**, **`--help`**||show help and usage|**`sh archboot --help`**|

> `--lang` sets only installer language (archboot supports all [languages](https://github.com/grm34/archboot/wiki/Language-code) available in Arch Linux ).

### Logs

Take a look in `/var/log/archboot` folder for installation logfiles.
