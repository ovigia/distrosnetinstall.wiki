# virtualização
três métodos a testar
* [lxc e lxd](#lxc-e-lxd)
* [kvm](#kvm)
* [vbox](#vbox)

### lxc e lxd
- [lxc wikipedia](https://en.wikipedia.org/wiki/LXC)
- [lxd wikipedia]()
- [lxc](https://linuxcontainers.org/lxc/introduction/)
- [lxd](https://linuxcontainers.org/lxd/)
- [Linux Containers - ArchWiki](https://wiki.archlinux.org/index.php/Linux_Containers)
- [LXC - Debian Wiki](https://wiki.debian.org/LXC)
- [The LXD pure-container hypervisor | Containers | Ubuntu](https://www.ubuntu.com/containers/lxd)



### kvm
- [HOWTO - KVM](https://www.linux-kvm.org/page/HOWTO)
- [QEMU - ArchWiki](https://wiki.archlinux.org/index.php/QEMU#Installation)
- [KVM - ArchWiki](https://wiki.archlinux.org/index.php/KVM)
- [KVM - Debian Wiki](https://wiki.debian.org/KVM)
- [SPICE - KVM](https://www.linux-kvm.org/page/SPICE)
- [How to install KVM server on Debian Linux 9 Headless Server - nixCraft](https://www.cyberciti.biz/faq/install-kvm-server-debian-linux-9-headless-server/)
- [How to Install and Use QEMU on Debian 9 – Linux Hint](https://linuxhint.com/install_qemu_debian/)
- [Install And Set Up KVM On Ubuntu 18.04 Bionic Beaver Linux - LinuxConfig.org](https://linuxconfig.org/install-and-set-up-kvm-on-ubuntu-18-04-bionic-beaver-linux)

```
$ lscpu | grep Virt
Virtualization:        VT-x
```


```
# apt install qemu-kvm libvirt-clients qemu-utils libvirt-daemon-system
# adduser <youruser> libvirt
# adduser <youruser> libvirt-qemu
```

`# virsh list --all`

>There is no gir1.2-spice-client-gtk-3.0 in Ubuntu 18.04/Mint 19 because it was renamed.
sudo apt install **gir1.2-spiceclientgtk-3.0**



### vbox
- [Oracle VM VirtualBox](https://www.virtualbox.org/)
- [How to increase Virtualbox disk size Ubuntu/Windows/MacOS | H2S Media](https://www.how2shout.com/how-to/increase-virtualbox-disk-size-ubuntu-macos-windows.html)

>Copy the Path of your VDI/VHD/VMDK Virtual Drive

```
VBoxManage modifymedium "path you copied above" --resize amount
```