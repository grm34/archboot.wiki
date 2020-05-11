## Welcome in the archboot wiki 📝

## Usage

**1.** Reboot computer, open Boot Selection Menu and boot on the USB device

**2.** Select _**Boot Arch Linux (x86_64)**_ on the install menu of Arch Linux

* > _Use **loadkeys** to set keyboard layout if needed (e.q., for azerty run `loqdkeys fr`)._

**3.** Download Arch Linux installer _`wget tiny.cc/archboot`_

**4.** Run Arch Linux installer _`sh archboot`_

| Option | Argument | Description | Example |
|:------ |:-------- |:----------- |:------- |
|_`-l`_, _`--lang`_|`language`|set installer language|_`sh archboot -l french`_|
|_`-k`_, _`--keyboard`_|`keyboard`|run loadkeys on start|_`sh archboot -k azerty`_|
|_`-h`_, _`--help`_||show help and usage|_`sh archboot --help`_|

* > _`--lang` sets only installer language (archboot supports all [languages](https://github.com/grm34/archboot/wiki/Language-code) available in Arch Linux)._
* > _`--keyboard` supports as well country codes, language codes and keyboard layouts._

## Logs

Take a look in `/var/log/archboot` folder for installation logfiles.
