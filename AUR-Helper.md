AUR helpers automate usage of the [Arch User Repository](https://wiki.archlinux.org/index.php/Arch_User_Repository). In particular, they may automate the following tasks:

* searching for packages published on the AUR.
* resolving of dependencies between AUR packages.
* retrieve and build AUR packages.
* retrieve web content, such as user comments.
* submission of AUR packages.

[Pacman](https://wiki.archlinux.org/index.php/Pacman) only handles updates for pre-built packages in its repositories. AUR packages are redistributed in form of [PKGBUILDs](https://wiki.archlinux.org/index.php/PKGBUILD) and need an AUR helper to automate the re-build process. However, keep in mind that a rebuild of package may be required when its shared library dependencies are updated, not only when the package itself is updated.

> _archboot already supports_

* [yay](https://github.com/Jguer/yay)
* [pamac-aur](https://gitlab.manjaro.org/applications/pamac)
* [trizen](https://github.com/trizen/trizen)
* [pacaur](https://github.com/E5ten/pacaur)
* [pakku](https://github.com/kitsunyan/pakku)
* [pikaur](https://github.com/actionless/pikaur)
