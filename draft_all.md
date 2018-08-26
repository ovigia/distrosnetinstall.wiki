# draft all
info que vou descobrindo, enquanto não coloco nas páginas correctas.

[DebianTesting - Debian Wiki](https://wiki.debian.org/DebianTesting) `muito **importante**, explica como se deve usar a testing

>How Debian Testing Works
Packages from Debian Unstable enter the next-stable testing distribution automatically, when a list of requirements is fulfilled:

    - The package has been in "unstable" at least for 2-10 days (depending on the urgency of the upload).
    - The package has been built for all the architectures which the present version in testing was built for.
    - Installing the package into testing will not make the distribution more uninstallable.
    - The package does not introduce new release critical bugs. 

>First thing is to assess the current state of testing. Have a look at the recent topics in the [debian-testing mailing list archive](https://lists.debian.org/debian-testing) and the [Status/Testing Wiki-Page](https://wiki.debian.org/Status/Testing). Besides using these specific resources you can also use the general [debian-user](https://lists.debian.org/debian-user) and [debian-devel](https://lists.debian.org/debian-devel) mailing lists, IRC channels #debian or #debian-next, and of course the [debian bug tracker](https://bugs.debian.org/). You may also have a look at the [DebianDesktopHowTo](https://wiki.debian.org/DebianDesktopHowTo). 

[Welcome | Xebian – a Debian based distro](https://xebian.org/)
>The goal of this project is to make an Xfce Debian based system that is much like Xubuntu.

[Shimmer Project](https://shimmerproject.org/)
>A collective founded in 2009 to make Open Source beautiful.

[List of Debian rolling release distributions - PCsuggest](https://www.pcsuggest.com/debian-rolling-release-distribution-list/)

[Debian minimal install guide step by step](https://www.pcsuggest.com/debian-minimal-install-guide/)
```
apt install sudo

usermod -aG sudo user_name

sudo apt install firmware-linux firmware-linux-free firmware-linux-nonfree

apt install network-manager
```









