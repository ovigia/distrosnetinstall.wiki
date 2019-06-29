ll
info que vou descobrindo, enquanto não coloco nas páginas correctas.

[DistroWatch.com: Put the fun back into computing. Use Linux, BSD.](https://distrowatch.com/)

**[Debian -- Razões para Escolher o Debian](https://www.debian.org/intro/why_debian)**

```
#cat /etc/debian_version
#lsb_release -a
#cat /etc/issue
```
![](https://leblogdolivyeahh.files.wordpress.com/2017/09/2017-09-17-1505640845_1600x900_scrot.png)

* [DebianTesting - Debian Wiki](https://wiki.debian.org/DebianTesting) `muito **importante**, explica como se deve usar a testing
* [FrontPage - Debian Wiki](https://wiki.debian.org/)
* [Debian -- Documentação](https://www.debian.org/doc/)
* [Debian -- Documentation](https://www.debian.org/doc/index.en.html)
* [Cartão de Referência Debian - refcard.pt_BR.pdf](https://www.debian.org/doc/manuals/refcard/refcard.pt_BR.pdf)
* [Debian -- Debian Developers' Manuals](https://www.debian.org/doc/devel-manuals.en.html)
* [Transition tracker](https://release.debian.org/transitions/)
* [Debian QA: dose tools](https://qa.debian.org/dose/debcheck.html)
- [Debate/initsystem/systemd - Debian Wiki](https://wiki.debian.org/Debate/initsystem/systemd)
* [FreedomBox/Manual - Debian Wiki](https://wiki.debian.org/FreedomBox/Manual)
* [FreedomBox/Hardware/VirtualBox - Debian Wiki](https://wiki.debian.org/FreedomBox/Hardware/VirtualBox)  
`VBoxManage guestproperty enumerate freedombox`
* [Chapter 6. Virtual networking](https://www.virtualbox.org/manual/ch06.html)
* [Debian Pastezone](https://paste.debian.net/)
* [mrneilypops - scrot and wall host!](https://scrot.moe/)
* [Tracking sid breakage / Help & Support (Other) / BunsenLabs Linux Forums](https://forums.bunsenlabs.org/viewtopic.php?pid=76063#p76063)
* [dist-upgrade helium to sid (unofficial) / BL & General Linux Discussion / BunsenLabs Linux Forums](https://forums.bunsenlabs.org/viewtopic.php?id=4741)
* [Stuff that rocks | suckless.org software that sucks less](https://suckless.org/rocks/)
* [Careful with systemd update](https://forum.siduction.org/index.php?topic=7222.0)
* [Minimal Debian • Daniel Wayne Armstrong](https://www.circuidipity.com/minimal-debian/)

As mega tools para lidar com as versões **testing** e **unstable** da Debian e derivadas desde que 100% compatíveis, como a [Kali Linux | Penetration Testing and Ethical Hacking Linux Distribution](https://www.kali.org/) ou [Parrot Project - The best choice for security experts, developers and crypto-addicted people.](https://www.parrotsec.org/index.php).

* [inxi smxi sgfxi svmi rbxi :: home page](https://smxi.org/)
* [smxi @github](https://github.com/smxi)
* [antiX-FAQ Guide to smxi](https://download.tuxfamily.org/antix/docs-antiX-17/FAQ/smxi.html)
* [Guide to smxi/sgfxi/inxi | MX Community](https://mxlinux.org/wiki/antix-faqs-applications/guide-smxisgfxiinxi)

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

[grml.org - Debian Live system / CD for sysadmins and texttool-users](https://grml.org/)

[Debian minimal install guide step by step](https://www.pcsuggest.com/debian-minimal-install-guide/)
```
apt install sudo

usermod -aG sudo user_name

sudo apt install firmware-linux firmware-linux-free firmware-linux-nonfree

apt install network-manager
```

[4.2. Installing, Step by Step](https://debian-handbook.info/browse/stable/sect.installation-steps.html)

[debian/installing.md at master · konklone/debian](https://github.com/konklone/debian/blob/master/installing.md)

[GettingHelpOnIrc - Debian Wiki](https://wiki.debian.org/GettingHelpOnIrc)

[Improve Font Rendering on Debian 8 By Installing Infinality and Ubuntu Fonts - LinuxBabe](https://www.linuxbabe.com/desktop-linux/improve-font-rendering-on-debian-8-by-install-infinality-and-google-fonts) `será que ainda é preciso esta configuração?`

[How to install a Debian 9 (Stretch) Minimal Server - Page 2 - Page 2](https://www.howtoforge.com/tutorial/debian-minimal-server/2/)

[virtualization - Is there something like "VirtualBox Guest Additions" for QEMU/KVM? - Ask Ubuntu](https://askubuntu.com/questions/819773/is-there-something-like-virtualbox-guest-additions-for-qemu-kvm)

[Download SPICE](https://www.spice-space.org/download.html)

[How to direct-install Debian SID rolling release using mini.iso (w/ screenshots)](https://haydenjames.io/direct-install-debian-sid-rolling-release-using-mini-iso-w-screenshots/); [DebianUnstable - Debian Wiki](https://wiki.debian.org/DebianUnstable)
>[mini.iso](http://ftp.debian.org/debian/dists/sid/main/installer-amd64/current/images/netboot/)

>[Index of /daily-images/amd64/daily/netboot](https://d-i.debian.org/daily-images/amd64/daily/netboot/)

[Openbox - Debian Wiki](https://wiki.debian.org/Openbox) `boa info`

[How to assemble a fast and minimal Debian Desktop using Openbox](https://prahladyeri.com/blog/2016/02/minimal-debian-desktop-setup.html)
```
 apt-get install network-manager
 apt-get install xorg openbox xdm
 apt-get install xbacklight pcmanfm lxappearance lxpanel gmrun gnome-terminal
```
>To make the panel automatically show up, add this to ~/.config/openbox/autostart file using nano or vim editors:
`lxpanel &`

>Based on my experience, **xbacklight doesn’t work with systemd.**

[NoDE: Debian Sid+Openbox | le blog d'Olivyeahh](https://leblogdolivyeahh.wordpress.com/2017/09/17/node-debian-sidopenbox/)

[Building a Custom Linux Environment With Openbox | John Ramsden](https://ramsdenj.com/2016/03/28/building-a-custom-linux-environment-with-openbox.html) `excelente distroinstall101`

[Openbox guide | urukrama's weblog](https://urukrama.wordpress.com/openbox-guide/) `mother of all manuals`
>[Openbox FAQ | urukrama's weblog](https://urukrama.wordpress.com/openbox-faq/)

[Debian Sid Desktop - Bit Binary Wiki](http://wiki.bitbinary.com/index.php/Debian_Sid_Desktop) `excelente distroinstall101`

[Openbox](http://openbox.org/wiki/Main_Page)

[Openbox - Wikipedia](https://en.wikipedia.org/wiki/Openbox)

[Openbox - ArchWiki](https://wiki.archlinux.org/index.php/openbox)

[Motho ke motho ka botho | K.Mandla's blog of Linux experiences](https://kmandla.wordpress.com/) `cli apps`
>[Inconsolation | Adventures with lightweight and minimalist software for Linux](https://inconsolation.wordpress.com/)

[Openbox - Community Help Wiki](https://help.ubuntu.com/community/Openbox)

[agarrharr/awesome-cli-apps: 🖥 📊 🕹 🛠 A curated list of command line apps](https://github.com/agarrharr/awesome-cli-apps) `cli apps`

[herrbischoff/awesome-command-line-apps: Use your terminal shell to do awesome things.](https://github.com/herrbischoff/awesome-command-line-apps) `cli apps`

[Best Command Line Apps [GNU/Linux]? : commandline](https://www.reddit.com/r/commandline/comments/1ccvyb/best_command_line_apps_gnulinux/) `cli apps`

[herrbischoff/awesome-command-line-apps: Use your terminal shell to do awesome things.](https://github.com/herrbischoff/awesome-command-line-apps) `cli apps`

[sindresorhus/awesome: Curated list of awesome lists](https://github.com/sindresorhus/awesome)

[LinuxCommand.org: Learn the Linux command line. Write shell scripts.](http://linuxcommand.org/index.php)
>[LinuxCommand.org: Tips, News And Rants: All-Text Linux Workstation](https://lcorg.blogspot.com/search/label/All-Text%20Linux%20Workstation)
>[LinuxCommand.org: Power Terminals](http://linuxcommand.org/lc3_adv_powerterm.php)

[GitHub does dotfiles - dotfiles.github.io](https://dotfiles.github.io/)

[DotShare.it](http://dotshare.it/)

[commandlinefu - All commands](https://www.commandlinefu.com/commands/browse)

[apt-get, aptitude, … pick the right Debian package manager for you](https://raphaelhertzog.com/2011/06/20/apt-get-aptitude-%e2%80%a6-pick-the-right-debian-package-manager-for-you/) `importante`
>It used to be annoying when apt-get did not track which packages were automatically installed while aptitude did, but now that both packages share this list, there’s no reason to avoid switching back and forth.

>I would recommend apt-get for the big upgrades (i.e. dist-upgrade from one stable to the next) because it will always find quickly a relatively good solution while aptitude can find several convoluted solutions (or none) and it’s difficult to decide which one should be used.

>On the opposite for regular upgrades in unstable (or testing), I would recommend “aptitude safe-upgrade“. It does a better job than apt-get at keeping on hold packages which are temporarily broken due to some not yet finished changes while still installing new packages when required. With aptitude it’s also possible to tweak dynamically the suggested operations while apt-get doesn’t allow this. And aptitude’s command line is probably more consistent: with apt-get you have to switch between apt-get and apt-cache depending on the operation that you want to do, aptitude on the other hand does everything by itself.

[DateTime - Debian Wiki](https://wiki.debian.org/DateTime)
>To see the time in the UTC timezone, use the command date --utc (or shorthand date -u). 

>To write the current system time to the hardware clock so that it can be recovered on subsequent restarts of the system, correct the system time as above, then use the command hwclock --systohc to save it to hardware 

>Modern Debian releases (2.2 and onwards) automatically saves the system time to hardware clock on proper shutdowns, and sets the system clock from hardware clock when it boots up. This is done by the script /etc/init.d/hwclock.sh.

[How to update Debian or Ubuntu Linux containers (lxc) VM - nixCraft](https://www.cyberciti.biz/faq/how-to-update-debian-or-ubuntu-linux-containers-lxc/)

[What is the command to update time and date from internet - Ask Ubuntu](https://askubuntu.com/questions/81293/what-is-the-command-to-update-time-and-date-from-internet)
>[official source](https://help.ubuntu.com/lts/serverguide/NTP.html)

>Instead do this to force the sync to happen now:
`sudo timedatectl set-ntp off`

>followed by:
`sudo timedatectl set-ntp on`

[aptosid Manuals - Welcome](http://manual.aptosid.com/en/welcome-en.htm) `meio desactualizado mas interessante`
>[aptosid Manuals - APT-Guide](http://manual.aptosid.com/en/sys-admin-apt-en.htm#apt-cook)

[How to direct-install Debian SID rolling release using mini.iso (w/ screenshots)](https://haydenjames.io/direct-install-debian-sid-rolling-release-using-mini-iso-w-screenshots/) `boas dicas`

[Kali Linux non-root install w/ screenshots](https://haydenjames.io/kali-linux-non-root-install-screenshots/) `interessante`
>This guide will walk you through the non-root install of Kali Linux (rolling) without the penetration testing tools. This is suited for users who are looking to use Kali Linux daily. Similar to Debian Testing but managed and maintained by the Kali Linux team. A rolling release of Debian via a single Kali repo. On first boot you will login with your_username. I’ve found Kali’s rolling Linux distro a most stable distro and with endless packages available making it very convenient. I’ll post some screenshots at the very end of my lightly customized Kali Linux + Gnome desktop.

>[Kali's Relationship With Debian | Kali Linux](https://docs.kali.org/policy/kali-linux-relationship-with-debian)  
>[Kali sources.list Repositories | Kali Linux](https://docs.kali.org/general-use/kali-linux-sources-list-repositories)  
>[09. The Kali Linux Dojo | Kali Linux](https://docs.kali.org/category/kali-dojo)  
>[Kali Linux Mini ISO Install | Kali Linux](https://docs.kali.org/installation/kali-linux-network-mini-iso-install)  
>[Kali Linux - Penetration Testing Distribution - Documentation](https://docs.kali.org/?cat_ID=3)

>[DebianUnstable - Debian Wiki](https://wiki.debian.org/DebianUnstable#What_are_some_best_practices_for_testing.2Fsid_users.3F)  
>[Referências Debian](https://www.debian.org/doc/manuals/debian-reference/)
>[Debian Policy Manual — Debian Policy Manual v4.2.1.0](https://www.debian.org/doc/debian-policy/)  

[Ubuntu/ForDebianDevelopers - Ubuntu Wiki](https://wiki.ubuntu.com/Ubuntu/ForDebianDevelopers#Licensing)

[Debian Sid based distros - - Other Distributions/OS - ArchLabs Linux](https://forum.archlabslinux.com/t/debian-sid-based-distros/205)

[VSIDO Changes Area](http://vsido.org/index.php?topic=1021.0)
>[New Test ISO's](http://vsido.org/index.php?topic=1136.0)

[news.siduction.org](https://news.siduction.org/)
>[Siduction Forum - Index](https://forum.siduction.org/)  
>[Upgrade Warnings (DE / EN)](https://forum.siduction.org/index.php?board=22.0)  
>[Siduction News (EN)](https://forum.siduction.org/index.php?board=21.0)

* [List of terminal emulators - Wikipedia](https://en.wikipedia.org/wiki/List_of_terminal_emulators)
* [List of applications - ArchWiki](https://wiki.archlinux.org/index.php/List_of_applications#Terminal_emulators)


[Introduction | Terminator](https://gnometerminator.blogspot.com/p/introduction.html)

![](https://2.bp.blogspot.com/-DYWH3IZubRI/TrmFBPxmyEI/AAAAAAAAAAA/nBGoP3U3ae4/s320/terminator-mad.png)

[Parrot Project - virtualbox-guest-additions](https://docs.parrotsec.org/doku.php/virtualbox-guest-additions) `muito bom`

[DistroWatch.com: Put the fun back into computing. Use Linux, BSD.](https://distrowatch.com/weekly.php?issue=20160314#tips) `como verificar ISOs usando gnupg etc`

[DistroWatch.com: heads](https://distrowatch.com/table.php?distribution=heads)
>heads is a privacy-focused Linux distribution designed to make it easy for users to access the Internet anonymously using the Tor network. heads is based on Devuan and features only free (libre) software. The Linux kernel has had non-free blobs removed.

[(41) Hacking Wi-Fi in Seconds with Airgeddon & Parrot Security OS - YouTube](https://www.youtube.com/watch?v=ejTPWPGP0GA)

[How To Get Thunderbird To Open Web Links In Default Browser (Chrome) - Linux Mint Community](https://community.linuxmint.com/tutorial/view/1391)

```
Go to Thunderbird Menu:  Edit-->Preferences

Click Config Editor

network.protocol-handler.warn-external.http

network.protocol-handler.warn-external.https

network.protocol-handler.warn-external.ftp
```
>passar todos a TRUE

[Tracking sid breakage / Help & Support (Other) / BunsenLabs Linux Forums](https://forums.bunsenlabs.org/viewtopic.php?id=4743)  
>[dist-upgrade helium to sid (unofficial) / BL & General Linux Discussion / BunsenLabs Linux Forums](https://forums.bunsenlabs.org/viewtopic.php?id=4741)  
>[Help / BunsenLabs Linux Forums](https://forums.bunsenlabs.org/help.php#bbcode)  
>[ovigia (ovigia) - mrneilypops](https://scrot.moe/ovigia) `scrot images para forum etc, tipo pastebin`

[The Definitive Guide to password-store – Mathew Robinson – Medium](https://medium.com/@chasinglogic/the-definitive-guide-to-password-store-c337a8f023a1)

[Common Git mistakes and how to fix them – Ankur Biswas – Medium](https://medium.com/@i_AnkurBiswas/common-git-mistakes-and-how-to-fix-them-10184cd5fa77)

[toringe/multi-pass: Multi-user password-store](https://github.com/toringe/multi-pass)

[The perfect password manager — palkeo](https://www.palkeo.com/sys/perfect-password-manager.html)

[SSH autocompletion, jumphost automation and other tips](https://www.redpill-linpro.com/sysadvent/2015/12/21/ssh-tips.html)
>It easy to configure ssh to work through a jump host - assuming connections to anyhost.mydoma.in should be routed through jump.mydoma.in:
```
Host *.mydoma.in !jump.mydoma.in
  ProxyCommand  ssh -T jump.mydoma.in netcat -q 0 %h %p
```
>(“-q 0” may not be supported by all versions of netcat - skip it if it’s causing you problems)
>Now, all ssh connections to anyhost.mydoma.in will be routed through jump.mydoma.in

>Autocomplete SSH hostnames
This is an easy way of using tab to autocomplete SSH hostnames.
Simply add the following to your ~/.bashrc:

```
complete -W "$(echo `cat ~/.ssh/known_hosts | cut -f 1 -d ' ' | \
sed -e s/,.*//g | uniq | grep -v "\["`;)" ssh
```

>This will autocomplete the hostname you ssh to, by pressing tab, based on the current entries in your ~/.ssh/known_hosts file.  
Keep in mind that this will only work as intended with clear-text hostnames in ~/.ssh/known_hosts - which is not the default behavior on all distributions.

>The relevant ssh configuration:
```
Host *
  HashKnownHosts no
```

>SSH hidden shell
Most people probably know about the ~. to terminate a connection but openssh also provides a number of other usefull commands like f.ex ~? and ~C
```
user@someserver:~$ ~?
Supported escape sequences:
 ~.   - terminate connection (and any multiplexed sessions)
 ~B   - send a BREAK to the remote system
 ~C   - open a command line
 ~R   - request rekey
 ~V/v - decrease/increase verbosity (LogLevel)
 ~^Z  - suspend ssh
 ~#   - list forwarded connections
 ~&   - background ssh (when waiting for connections to terminate)
 ~?   - this message
 ~~   - send the escape character by typing it twice
(Note that escapes are only recognized immediately after newline.)
```

[Perform multiple SSH hops with SSH config and a jump host](https://blog.linuxserver.io/2016/12/02/perform-multiple-ssh-hops-with-ssh-config/)
>[Using an SSH Bastion Host - Scott's Weblog - The weblog of an IT pro focusing on cloud computing, Kubernetes, Linux, containers, and networking](https://blog.scottlowe.org/2015/11/21/using-ssh-bastion-host/)

>[Top 20 OpenSSH Server Best Security Practices - nixCraft](https://www.cyberciti.biz/tips/linux-unix-bsd-openssh-server-best-practices.html)

>[A Follow Up on SSH Bastion Hosts - Scott's Weblog - The weblog of an IT pro focusing on cloud computing, Kubernetes, Linux, containers, and networking](https://blog.scottlowe.org/2016/09/13/ssh-bastion-host-follow-up/)

>[Using SSH Through A Bastion Host Transparently – Tenmilesquare](https://tenmilesquare.com/using-ssh-through-a-bastion-host-transparently/)

>[Transparent SSH tunnel through a bastion host – oneops work](https://myopswork.com/transparent-ssh-tunnel-through-a-bastion-host-d1d864ddb9ae)

>[Convenient SSH proxying through a bastion host – William Tsoi – Medium](https://medium.com/@williamtsoi/convenient-ssh-proxying-through-a-bastion-host-cef9eb832100)

>[moul/advanced-ssh-config: make your ssh client smarter](https://github.com/moul/advanced-ssh-config)

[How to use a man page: Faster than a Google search | Opensource.com](https://opensource.com/article/17/7/using-man-pages)
>Man pages are divided into sections referenced by numbers:

    General user commands
    System calls
    Library functions
    Special files and drivers
    File formats
    Games and screensavers
    Miscellanea
    System administration commands and daemons

[Linux man pages online](http://man7.org/linux/man-pages/index.html)  
>[FreeBSD Manual Pages](https://www.freebsd.org/cgi/man.cgi)  
>[DragonFly On-Line Manual Pages : ()](https://leaf.dragonflybsd.org/cgi/web-man)  
>[OpenBSD manual pages](https://man.openbsd.org/cgi-bin/man.cgi)  
>[TLDR pages](https://tldr.sh/)  
>[bro: just get to the point!](http://bropages.org/)

[Yet another way to read beautifully formatted man pages - Mac OS X Hints](https://hints.macworld.com/article.php?story=20090511115821563)

```
 Just add the following lines to .profile (or .bash_profile or whatever applies to your situation) in your home folder.

tman()
{
man "${1}" | col -b | open -f -a "TextEdit"
}

For those of who like to use vim:

vman()
{
man "${1}" | col -bx | view -
}

Actually, if you're using vim, put this into your .vimrc:

runtime! ftplugin/man.vim

and then, from inside vim, you can type ":Man whatever" (yes, the M must be uppercase) to get nice syntax-colored (you do have syntax on in your .vimrc, right?) man pages in a split window inside vim. Great for referring to documentation while writing scripts.
```

[Idle Time » Blog Archive » Colorized man pages: Understood and customized](https://boredzo.org/blog/archives/2016-08-15/colorized-man-pages-understood-and-customized)

```
or you can add the following to your ~/.profile and not override default commands - they're just environment variables anyway

export LESS_TERMCAP_mb=$'\e'"[1;31m"
export LESS_TERMCAP_md=$'\e'"[1;31m"
export LESS_TERMCAP_me=$'\e'"[0m"
export LESS_TERMCAP_se=$'\e'"[0m"
export LESS_TERMCAP_so=$'\e'"[1;44;33m"
export LESS_TERMCAP_ue=$'\e'"[0m"
export LESS_TERMCAP_us=$'\e'"[1;32m"
```

[Colorized man pages | Hacker News](https://news.ycombinator.com/item?id=12296000)
```
Either

    export PAGER=most

or

    export MANPAGER=most

depending on whether you want to use most for all paging or just paging of man pages.
```

>I use vim to get colorized pages and drill down to other referenced man pages. Search for MANPAGER in:
http://www.pixelbeat.org/settings/.bashrc 
```
# for mc, cvs, svn, ...
export EDITOR=vim

# Use vim to browse man pages. One can use Ctrl-[ and Ctrl-t
# to browse and return from referenced man pages. ZZ or q to quit.
# Note initially within vim, one can goto the man page for the
# word under the cursor by using [section_number]K.
# Note we use bash explicitly here to support process substitution
# which in turn suppresses the "Vim: Reading from stdin..." warning.
export MANPAGER='bash -c "vim -MRn -c \"set ft=man nomod nolist nospell nonu\" \
-c \"nm q :qa!<CR>\" -c \"nm <end> G\" -c \"nm <home> gg\"</dev/tty <(col -b)"'
# GROFF_NO_SGR is required with man-db which uses grotty to
# output SGR codes by default when attached to a terminal.
# We want vim to highlight the raw text, so disable that feature.
# Also see MANPAGER in my .vimrc for extra handling to support
# ctrl-[ with man-db
export GROFF_NO_SGR=1
# Another option is to use $VIMRUNTIME/macros/less.sh
# though I find that less effective
```

[Openbox:Pipemenus - Openbox](http://openbox.org/wiki/Openbox:Pipemenus)

[The Ultimate Minimal Ubuntu Installation Guide (i3 or OpenBox)](https://ubuntuforums.org/showthread.php?t=2361552)

`apt install lightdm lightdm-gtk-greeter lightdm-gtk-greeter-settings openbox obconf obmenu wicd ubuntu-drivers-common mesa-utils mesa-utils-extra compton xorg xserver-xorg nautilus gnome-terminal intel-microcode`

[Help:Bindings - Openbox](http://openbox.org/wiki/Help:Bindings)
>[Openbox - Debian Wiki](https://wiki.debian.org/Openbox)  
[Openbox - ArchWiki](https://wiki.archlinux.org/index.php/openbox)  
[Linux: LXDE/Openbox, Change Keyboard Shortcuts](http://xahlee.info/linux/linux_lxde_add_key_shortcuts.html)  
`You need to install **wmctrl** for switching windows by name.`  
[10 must-have key and mouse binding configs in Openbox](http://melp.nl/2011/01/10-must-have-key-and-mouse-binding-configs-in-openbox/)
[BurntSushi/pytyle3: An updated (and much faster) version of pytyle that uses xpybutil and is compatible with Openbox Multihead.](https://github.com/BurntSushi/pytyle3)  
[LXDE/Openbox keyboard shortcuts cheat sheet | DaveDen](https://daveden.wordpress.com/2012/09/21/lubuntu-keyboard-shortcuts-cheat-sheet/)  
[Lubuntu LXDE OpenBox Desktop keyboard shortcuts](http://www.comfsm.fm/~dleeling/tech/lubuntu-lxde-openbox-desktop-keyboard-shortcuts.html)  

```
Ubuntu/Debian: sudo apt-get install psensor redshift-gtk synapse clipit caffeine  
Arch Linux: sudo pacman -S synapse clipit redshift yaourt -S caffeine-ng psensor
```

[6.4. Installing the VirtualBox Guest Additions](https://docs.oracle.com/cd/E36500_01/E36502/html/qs-guest-additions.html)

[Gnome-keyring | MX Community](https://mxlinux.org/wiki/system/gnome-keyring)

```
Default keyring already exists
If you already have a password-store “Default keyring” in use by an app such as Chromium or Skype, which hold your passwords and its internal encryption keys, you can secure this keyring with a password and automatically unlock the keyring on application request by means of the PAM-Login-keyring mechanism.

Follow these steps to secure and enable auto-unlock of existing “Default keyring” (using Chromium as the example):
- close Chromium
- open „Password and Keys“
- right click on your existing password store “Default keyring” → set default
- right click on “Default keyring” to verify or change existing password
Now the trick:
- right click on you existing “Default keyring” password store → Lock
And now - this is important:
- right click again on your existing “Default keyring” password store → Unlock
→ Click on “Automatically unlock this keyring whenever I’m logged in”
and enter the password of your “Default keyring”.

Logout, login and to verfiy with „Password and Keys“ that you login-keyring is unlocked
and you “Default keyring” is still locked.

3-kr-log-def-locked.png

Now open chromium and verify that the “Default keyring”
used by chromum get’s automaticaly unlocked.
```

>File systems for solid state drives (SSDs) https://distrowatch.com/weekly.php?issue=20180917#news

>Seeking-a-solid-file-system asks: I'm considering replacing my laptop's HDD for a SSD. However, I'd like to know the current state of development of Btrfs, XFS, ext4 and even ZFS for Linux. In short, is it still better (for a home/office user) to keep using ext4 or are other file systems are already mature enough to give them a try? I'd like to keep my data safe, but I'd also like to get the better performance and longevity for a SSD disk.

>In addition, I've read somewhere that while using a SSD I should not have a swap partition. Is this true?

>DistroWatch answers: Each of the file systems listed (Btrfs, ext4, XFS and ZFS) are mature and should be stable on any modern Linux distribution, at least running in a laptop. Btrfs has (reportedly) some lingering issues in RAID environments, but that is not going to affect most people. That being said, I typically recommend people stick with their distribution's default file system unless you know you have a specific case where another file system should be used.

>For example, if you feel you really want to use file system snapshots, then go ahead and set up a Btrfs volume. Or if you need to transfer file system snapshots between multiple operating systems then ZFS makes a lot of sense. But if you do not have a particular use case in mind, then I suggest sticking with whatever file system your distribution recommends. (Usually this is ext4 on most Linux distributions, Btrfs on openSUSE and XFS on the Red Hat family of distributions.) None of these file systems is particular suited for (or a poor match with) SSDs.

>Moving on to the swap space question, I think it is worth looking at where the advice against using swap on SSDs came from. When SSDs first hit the market one of the big drawbacks was that storage areas of an SSD could wear out after being written to a certain number of times. This meant that the operating system would need to work around burned out areas of the storage device. For most files this was not a big problem, but if a file system kept using the same specific area of the SSD over and over, that section of the SSD could be worn out. This was considered a problem for file systems that used a journal, for example, because the journal is written to the same place on disk each time.

>This gave rise to the idea that SSDs should not be used with journaled file systems, swap space or other region-specific tasks. However, over the years SSDs became more resilient and could be written to for years before burning out. Burning out an SSD has not been a serious concern for at least a decade. Even with enterprise-level workloads, SSDs will last for years. In short, don't worry about how you use the SSD, its endurance should be about the same as a spinning hard drive's.

>Specifically on the topic of swap space, the advice you read was backward, in my opinion. Since reading from random locations on an SSD is faster than from a spinning drive, SSDs are ideally geared toward being used for a swap partition. 

[How to build rpm packages | Opensource.com](https://opensource.com/article/18/9/how-build-rpm-packages)

[unix121/i3wm-themer: My collection of Themes and scripts for i3-wm](https://github.com/unix121/i3wm-themer)

![](https://raw.githubusercontent.com/unix121/i3wm-themer/master/workflow/workflow.gif)

[addy-dclxvi/almighty-dotfiles: A dump repository of my dotfiles since the first time I learned ricing. So everything is really messy here.](https://github.com/addy-dclxvi/almighty-dotfiles)

![](https://raw.githubusercontent.com/addy-dclxvi/almighty-dotfiles/master/preview-skippy.jpg)

[pavanjadhaw/etc: 🍁 dotfiles || plain text configuration files for my linux system](https://github.com/pavanjadhaw/etc)

[BU-603: How to Calibrate a “Smart” Battery – Battery University](https://batteryuniversity.com/index.php/learn/article/battery_calibration)
>[How to Prolong Lithium-based Batteries - Battery University](https://batteryuniversity.com/index.php/learn/article/how_to_prolong_lithium_based_batteries)

[exa · a modern replacement for ls](https://the.exa.website/)

[Browser Reaper](https://www.reaperbugs.com/index)

#### markdown editors online
- [Online Markdown Editor - Dillinger, the Last Markdown Editor ever.](https://dillinger.io/)
- [Upmath: Markdown & LaTeX Online Editor](https://upmath.me/)
- [StackEdit](https://stackedit.io/app#)

---

[Ubuntu: Better fonts than Windows | Infosec scribbles](https://pandasauce.org/post/linux-fonts/)

[z3bra.org - monochromatic blog](http://blog.z3bra.org/2015/01/you-are-the-wm.html)
>wmutils stands for "window manipulation utilities".

[gnotclub/xst: st fork that uses Xresources and some pretty good patches](https://github.com/gnotclub/xst)

[Ask Ars: “My SSD does garbage collection, so I don’t need TRIM… right?” | Ars Technica](https://arstechnica.com/gadgets/2015/04/ask-ars-my-ssd-does-garbage-collection-so-i-dont-need-trim-right/)

#### dica newsboat
[Use Newsboat rss reader and mpv to subscribe and play bsdnow youtube feed | The FreeBSD Forums](https://forums.freebsd.org/threads/use-newsboat-rss-reader-and-mpv-to-subscribe-and-play-bsdnow-youtube-feed.67600/)

[Kill the Newsletter!](https://www.kill-the-newsletter.com/)

[Podsync - Turn YouTube channels into podcast feeds](https://podsync.net/)

>I installed task-spooler to solve this problem. The macro I have set is this:

`macro m set browser "tsp mpv %u" ; open-in-browser-and-mark-read ; set browser "w3m %u"`

>What this does is send the video to mpv through the task-spooler (with the tsp command). This has an added benefit that if you launch a bunch of videos it'll play them one after the other instead of at the same time.

- [Pass - ArchWiki](https://wiki.archlinux.org/index.php/Pass)
- [reinefjord/pass2csv: Export 'pass' password store to csv](https://github.com/reinefjord/pass2csv)
- [Command line password management with pass « Just another Linux geek](https://blog.christophersmart.com/2016/08/10/command-line-password-management-with-pass/)
- [The Definitive Guide to password-store – Mathew Robinson – Medium](https://medium.com/@chasinglogic/the-definitive-guide-to-password-store-c337a8f023a1)

```
In the latter case, a simple shell script like this oneliner (I'm sure
this is possible more beautiful, this is rather crude):
  find ~/.password-store -iname \*.gpg | sed 's,.*\.password-store/,,' |
sed 's,\.gpg,,' | xargs -n1 -I{} bash -c "echo {}; cat
~/.password-store/{}.gpg | gpg -d; echo "
```

>You can do this if you are running gpg-agent (and your passphrase is loaded), by looping through the files in your password store and writing them to a separate file.
You do have to strip the leading directories from the path ($PASSWORD_STORE_DIR) and the .gpg extension from each of the files in the subdirectories, but otherwise it is straightforward enough:

```
#!/usr/bin/env bash
# export passwords to external file

shopt -s nullglob globstar
prefix=${PASSWORD_STORE_DIR:-$HOME/.password-store}

for file in "$prefix"/**/*.gpg; do                           
    file="${file/$prefix//}"
    printf "%s\n" "Name: ${file%.*}" >> exported_passes
    pass "${file%.*}" >> exported_passes
    printf "\n\n" >> exported_passes
done
```

- [Mps-youtube - A Commandline YouTube Player And Downloader](https://www.ostechnix.com/mps-youtube-commandline-youtube-player-downloader/)
- [mps-youtube/mps-youtube: Terminal based YouTube player and downloader](https://github.com/mps-youtube/mps-youtube)
- [Audio-only youtube player - Unix & Linux Stack Exchange](https://unix.stackexchange.com/questions/229787/audio-only-youtube-player)

```
sudo apt install python3-pip
sudo pip3 install mps-youtube
mpsyt

set search_music false >search all, music etc
set show_video true >plays audio and video

[sudo] pip3 install mps-youtube --upgrade
```
[Making a scratchpad/"dropdown" terminal in bspwm : bspwm](https://www.reddit.com/r/bspwm/comments/85hr4c/making_a_scratchpaddropdown_terminal_in_bspwm/)

[clipboard - Copying & Pasting with URxvt - Unix & Linux Stack Exchange](https://unix.stackexchange.com/questions/212360/copying-pasting-with-urxvt)

```
Load a resource file (such as the conventional .Xresources), replacing any current settings:

$ xrdb ~/.Xresources

Load a resource file, and merge with the current settings:

$ xrdb -merge ~/.Xresources

```

```
! ******************
! urxvt config
! ******************

! Disable Perl extension
! If you do not use the Perl extension features, you can improve the security
! and speed by disabling Perl extensions completely. 
URxvt.perl-ext:
URxvt.perl-ext-common:

! Font spacing
! By default the distance between characters can feel too wide. It's controlled
! by this entry: 
! URxvt.letterSpace: -1

! -- Fonts -- !
URxvt.font:xft:Monospace:pixelsize=13
URxvt.boldfont:xft:Monospace-Bold:pixelsize=13
!URxvt*font:  -xos4-terminus-medium-*-*-*-14-*-*-*-*-*-iso8859-15,xft:terminus:pixelsize:12
!URxvt*boldFont:  -xos4-terminus-bold-*-*-*-14-*-*-*-*-*-iso8859-15,xft:terminus:bold:pixelsize:12
!URxvt*italicFont:  xft:Bitstream Vera Sans Mono:italic:autohint=true:pixelsize=12
!URxvt*boldItalicFont:  xft:Bitstream Vera Sans Mono:bold:italic:autohint=true:pixelsize=12

! Disable scrollbar
!URxvt*scrollBar: false

! Scrollbar style - rxvt (default), plain (most compact), next, or xterm
URxvt.scrollstyle: plain

! Background color
!URxvt*background: black
URxvt*background: #1B1B1B

! Font color
!URxvt*foreground: white
URxvt*foreground: #00FF00

! Other colors
URxvt*color0: black
!URxvt*color1: red3
URxvt*color1: #CD0000
URxvt*color2: green3
!URxvt*color3: yellow3
URxvt*color3: #C4A000
URxvt*color4: blue2
!URxvt*color4: #3465A4
URxvt*color5: magenta3
URxvt*color6: cyan3
URxvt*color7: gray90
URxvt*color8: grey50
URxvt*color9: red
URxvt*color10: green
URxvt*color11: yellow
!URxvt*color12: blue
URxvt*color12: #3465A4
URxvt*color13: magenta
URxvt*color14: cyan
URxvt*color15: white
! ******************
! /urxvt config
! ******************
```
[How to make urxvt look like gnome-terminal - SaltyCrane Blog](https://www.saltycrane.com/blog/2009/11/how-make-urxvt-look-gnome-terminal/)

[rxvt-unicode settings for gnome-terminal-like colors](https://gist.github.com/rafaelmartins/5702105)

[rxvt-unicode for gnome-terminal refugees : Inside 245-5D](http://blog.ezyang.com/2010/01/rxvt-unicode-for-gnome-terminal-refugees/)

[X Window selection - Wikipedia](https://en.wikipedia.org/wiki/X_Window_selection)

[autocutsel](http://www.nongnu.org/autocutsel/)
>Autocutsel tracks changes in the server's cutbuffer and CLIPBOARD selection. When the CLIPBOARD is changed, it updates the cutbuffer. When the cutbuffer is changed, it owns the CLIPBOARD selection. The cutbuffer and CLIPBOARD selection are always synchronized. Since the VNC client synchronizes the Windows' clipboard and the server's cutbuffer, all three "clipboards" are always kept synchronized. When you copy some text in Windows, the cutbuffer and the CLIPBOARD selection are updated. When you copy text on the server using either the cutbuffer or the CLIPBOARD selection, the Windows's clipboard is always updated.

>You can also use autocutsel to track the PRIMARY selection to copy text when it's selected. To do this, simply run autocutsel with the arguments **_"-s PRIMARY"_**

>Some softwares (like Open Office Writer) have trouble when the PRIMARY selection is requested before the mouse button is released. As a workaround, you can run autocutsel with the **_"-buttonup"_** option and it will only get the selection when the first mouse button is not pressed.

>You can make urxvt copy to both Primary and Clipboard with the selection-to-clipboard perl extenion. This keeps them in sync, so you just copy once in urxvt and it should work in applications that use either.
```
URxvt.perl-ext-common: selection-to-clipboard
```

[rxvt-unicode for gnome-terminal refugees : Inside 245-5D](http://blog.ezyang.com/2010/01/rxvt-unicode-for-gnome-terminal-refugees/)
```
URxvt*background: #2B2B2B
URxvt*foreground: #DEDEDE
URxvt*font: xft:Monospace:pixelsize=12
URxvt*boldFont: xft:Monospace:bold:pixelsize=12
URxvt*saveLines: 12000
URxvt*scrollBar: false
URxvt*scrollstyle: rxvt

URxvt*perl-ext-common: default,matcher
URxvt*urlLauncher: firefox
URxvt*matcher.button: 1
URxvt*colorUL: #86a2be

! black
URxvt*color0  : #2E3436
URxvt*color8  : #555753
! red
URxvt*color1  : #CC0000
URxvt*color9  : #EF2929
! green
URxvt*color2  : #4E9A06
URxvt*color10 : #8AE234
! yellow
URxvt*color3  : #C4A000
URxvt*color11 : #FCE94F
! blue
URxvt*color4  : #3465A4
URxvt*color12 : #729FCF
! magenta
URxvt*color5  : #75507B
URxvt*color13 : #AD7FA8
! cyan
URxvt*color6  : #06989A
URxvt*color14 : #34E2E2
! white
URxvt*color7  : #D3D7CF
URxvt*color15 : #EEEEEC

>To complete my transition, the following* mimics gnome-terminal’s default behavior when scrolling back in the buffer (i.e. new output doesn’t cause a jump to the bottom).

URxvt*scrollTtyOutput: false
URxvt*scrollWithBuffer: true
URxvt*scrollTtyKeypress: true
```

>To copy between xterm and other programs/documents/...
Add to the file ~/.Xresources (or create):

`XTerm*selectToClipboard: true`

- [daedreth/URXVTConfig: A graphical user interface tool for configuration of the rxvt-unicode terminal emulator.](https://github.com/daedreth/URXVTConfig)
![](https://camo.githubusercontent.com/a8fec3f2c8f15edf7ed7fe9e4ac56de65943f909/687474703a2f2f692e696d6775722e636f6d2f76436e696a48782e706e67)

- [Hidden gems of xterm - Lukáš Zapletal](https://lukas.zapletalovi.com/2013/07/hidden-gems-of-xterm.html)

[Helena Coelho wallpapers - wallhaven.cc](https://alpha.wallhaven.cc/tag/9897)

[leandroramos/fluxbox_laptop: Fluxbox optimized for laptops](https://github.com/leandroramos/fluxbox_laptop)

- [#anime, #landscape, #nature, #fantasy art, #minimalism, #vector, #anime girls, #artwork, #clouds, #mountains | Wallpaper No. 11707 - wallhaven.cc](https://alpha.wallhaven.cc/wallpaper/11707)
- [#anime girls, #sword, #minimalism, #Touhou, #Konpaku Youmu | Wallpaper No. 686551 - wallhaven.cc](https://alpha.wallhaven.cc/wallpaper/686551)
- [#Mark Kirkpatrick, #digital art, #low poly, #artwork, #minimalism, #illustration, #landscape, #reflection, #Sun, #mountains, #iceberg, #3D | Wallpaper No. 680441 - wallhaven.cc](https://alpha.wallhaven.cc/wallpaper/680441)
- [#blonde, #anime, #manga, #anime girls, #simple background, #minimalism, #black background | Wallpaper No. 674304 - wallhaven.cc](https://alpha.wallhaven.cc/wallpaper/674304)
- [#digital art, #animals, #minimalism, #fox | Wallpaper No. 669395 - wallhaven.cc](https://alpha.wallhaven.cc/wallpaper/669395)
- [#mountains, #trees, #Moon, #landscape, #stars, #artwork, #minimalism, #mist | Wallpaper No. 625519 - wallhaven.cc](https://alpha.wallhaven.cc/wallpaper/625519)
- [#anime, #samurai | Wallpaper No. 649915 - wallhaven.cc](https://alpha.wallhaven.cc/wallpaper/649915)
- [#cowboys, #warrior, #samurai, #artwork | Wallpaper No. 52606 - wallhaven.cc](https://alpha.wallhaven.cc/wallpaper/52606)
- [#cowboys, #samurai, #Red Steel 2, #Red Steel, #artwork, #fantasy art, #Japan, #video games | Wallpaper No. 60192 - wallhaven.cc](https://alpha.wallhaven.cc/wallpaper/60192)
- ![](https://wallpapers.wallhaven.cc/wallpapers/full/wallhaven-85886.jpg)
- [#women, #samurai, #katana, #artwork, #snowing, #fan art | Wallpaper No. 688395 - wallhaven.cc](https://alpha.wallhaven.cc/wallpaper/688395)
- [#anime, #landscape | Wallpaper No. 167183 - wallhaven.cc](https://alpha.wallhaven.cc/wallpaper/167183)
- [#anime, #landscape, #butterfly | Wallpaper No. 39742 - wallhaven.cc](https://alpha.wallhaven.cc/wallpaper/39742)
- [#Wonder Woman, #Gal Gadot, #women, #DC Comics, #sword, #shield | Wallpaper No. 575837 - wallhaven.cc](https://alpha.wallhaven.cc/wallpaper/575837)
- ![](https://wallpapers.wallhaven.cc/wallpapers/full/wallhaven-211890.jpg)
- [#anime, #mountains, #river, #nature, #landscape, #aurorae | Wallpaper No. 211894 - wallhaven.cc](https://alpha.wallhaven.cc/wallpaper/211894)
- [Leandro Ramos – Medium](https://medium.com/@leandroembu)
- [Guia Foca GNU/Linux by helioloureiro](http://helioloureiro.github.io/guiafocalinux/)
- [Debian Linux Configure Network Interface Cards - IP address and Netmasks - nixCraft](https://www.cyberciti.biz/faq/howto-configuring-network-interface-cards-on-debian/)
- [Curso de Servidor Linux Debian Completo - Módulo 02 - VirtualBox Configurações Básicas 02/03 - YouTube](https://www.youtube.com/watch?v=8D7ofNycjhQ&list=PLYI3TmXCT9q7Rqt4qtlcE9OEgYav3H_9C&index=7)
- [Linux mount and umount information and examples](https://www.computerhope.com/unix/umount.htm)
- [command line - How to access a usb flash drive from the terminal? - Ask Ubuntu](https://askubuntu.com/questions/37767/how-to-access-a-usb-flash-drive-from-the-terminal)
>Use udisksctl from package=udisks2 (in both Ubuntu and Debian).
- [A look at terminal emulators, part 1 [LWN.net]](https://lwn.net/Articles/749992/)
- [A look at terminal emulators, part 2 [LWN.net]](https://lwn.net/Articles/751763/)
- [True Colour (16 million colours) support in various terminal applications and terminals](https://gist.github.com/XVilka/8346728)
- [Typing with pleasure](https://pavelfatin.com/typing-with-pleasure/)
- [Quake Terminal - Terminator, Tilix, XFCE4-Terminal urxvt, xterm, Tilda / Scripts, Tutorials & Tips / BunsenLabs Linux Forums](https://forums.bunsenlabs.org/viewtopic.php?id=4651)
- [rxvt-unicode/Tips and tricks - ArchWiki](https://wiki.archlinux.org/index.php/Rxvt-unicode/Tips_and_tricks#Improved_Kuake-like_behavior_in_Openbox)
- [source-foundry/font-line: OpenType vertical metrics reporting and font line spacing adjustment tool](https://github.com/source-foundry/font-line)
- 



>Or you can only download one subtitle

`youtube-dl --write-sub --sub-lang en --skip-download URL`

`youtube-dl --list-subs https://www.youtube.com/watch?v=Ye8mB6VsUHw`

`youtube-dl --all-subs --skip-download https://www.youtube.com/watch?v=Ye8mB6VsUHw`

- [25:00 pomodoro](https://pomodoro-tracker.com/)
- [maim + xclip · brontolabs](https://brontosaurusrex.github.io/2018/08/11/maim-xclip/)
>Select part of a screen with mice and load that screenshot into clipboard

`maim -s /tmp/woot.png && xclip -selection clipboard -t image/png /tmp/woot.png && rm /tmp/woot.png`

https://forums.bunsenlabs.org/viewtopic.php?pid=75345#p75345

[urxvt blured bg · brontolabs](https://brontosaurusrex.github.io/2018/06/16/urxvt-blured-bg/)
`urxvt -blr 500x1 -tr -sh 65`
>This appears to only work when real transparency is off.

[Tmux shortcuts](https://brontosaurusrex.github.io/2018/03/16/tmux-shortcuts/)

[The Sixth Estate Tmux Only · brontolabs](https://brontosaurusrex.github.io/2018/03/14/the-sixt-estate-tmux-only/)

[insanum/gcalcli: Google Calendar Command Line Interface](https://github.com/insanum/gcalcli)

[mpv simple slideshow · brontolabs](https://brontosaurusrex.github.io/2017/02/10/mpv-simple-slideshow/)

[Adapta-gtk-theme-colorpack - www.gnome-look.org](https://www.gnome-look.org/p/1190851/)

[stretchbang · brontolabs](https://brontosaurusrex.github.io/stretchbang/)

![](https://cdn.scrot.moe/images/2017/11/10/stretchbang.png)

- [Variety | News about Variety Wallpaper Changer](https://peterlevi.com/variety/)
- [CopyQ](https://hluk.github.io/CopyQ/)

```
You can use **less +F** to start less in its "forward forever" mode. In this mode, less will behave like tail -f, ignoring the ends of files and providing a steady stream of text.

When you want to scroll, press Ctrlc. To re-enter forward forever mode, press F.

tail -f <file> | less



I almost always use less for this sort of thing. I've never used the "forward forever" mode, instead I've got by just using less's runtime shortcuts for scrolling:-

< - Scroll to beginning of stream

> - Scroll to end of stream

Note, that if the buffer is read from a file, and that file has had new content appended to it since less was first opened, then the new content will be visible, the next time > is pressed, even when not in "forward forever" mode.
```

gnu screen
```
Want a log of what you’re doing? Ctrl-A then H to toggle it on and off.
Want a screenshot? Ctrl-A then h.
```
[fabiospampinato/cliflix: Watch anything instantaneously, just write its name.](https://github.com/fabiospampinato/cliflix) `torrent`

[reproducible-builds.org](https://reproducible-builds.org/)

[FreeBSD Desktop – Part 17 – Automount Removable Media | 🆅🅴🆁🄼🄰🄳🅔🅝](https://vermaden.wordpress.com/2018/10/11/freebsd-desktop-part-17-automount-removable-media/)

-[A very useful .bashrc file : commandline](https://www.reddit.com/r/commandline/comments/9md3pp/a_very_useful_bashrc_file/)
- [gitlab.com/TheOuterLinux/Command-Line/raw/master/System/Terminals%20and%20Muxinators/bashrc/bashrc%20-%20Basic.txt](https://gitlab.com/TheOuterLinux/Command-Line/raw/master/System/Terminals%20and%20Muxinators/bashrc/bashrc%20-%20Basic.txt)

- [dtrx: Intelligent archive extraction](https://brettcsmith.org/2007/dtrx/)
- [atool](http://www.nongnu.org/atool/)

### [on terminal control](http://xn--rpa.cc/essays/term) `tudo sobre o terminal`

[Beginner’s Guide to Vim – Welcome to marioBytes Media](https://mariobytes.wordpress.com/2018/10/03/beginners-guide-to-vim/)

[Greg Hurrell - YouTube](https://www.youtube.com/channel/UCXPHFM88IlFn68OmLwtPmZA)

[Vim screencast #56: HTML email - YouTube](https://www.youtube.com/watch?v=blqvk-eth3E)

[cheat.sh/:firstpage](https://cheat.sh/)

[chubin/cheat.sh: the only cheat sheet you need](https://github.com/chubin/cheat.sh)

[DevDocs API Documentation](https://devdocs.io/)

[How to install xsettingsd on Debian Unstable (Sid) – Kreation Next – Support](https://kreationnext.com/support/how-to-install-xsettingsd-on-debian-unstable-sid/)

[Debian -- Details of package xsettingsd in sid](https://packages.debian.org/sid/xsettingsd)

>xsettingsd is a daemon that implements the XSETTINGS specification. It is intended to be small, fast, and minimally dependent on other libraries. It can serve as an alternative to gnome-settings-daemon for users who are not using the GNOME desktop environment but who still run GTK+ applications and want to configure things such as themes, font antialiasing/hinting, and UI sound effects. 

[GitHub does dotfiles - dotfiles.github.io](http://dotfiles.github.io/)

[Managing dotfiles with GNU stow - Alex Pearce](https://alexpearce.me/2016/02/managing-dotfiles-with-stow/)

[Use GNU Stow for your dotfiles (Example)](https://coderwall.com/p/ys4rfg/use-gnu-stow-for-your-dotfiles)

```
Enter GNU Stow

brew install stow # or any package manager
mkdir ~/dotfiles
cd dotfiles
mkdir vim
touch vim/.vimrc
git add vim
git commit -m "Adds vim files to repo"
stow vim #Drops everything inside vim/* to ~/
stow -D vim # Uninstalls vim files
```

[dotfiles - ArchWiki](https://wiki.archlinux.org/index.php/Dotfiles)

[Stow](https://www.gnu.org/software/stow/manual/stow.html#Terminology)

[GNU Stow: How to stow only selected files/folders? - Unix & Linux Stack Exchange](https://unix.stackexchange.com/questions/121910/gnu-stow-how-to-stow-only-selected-files-folders)

```
stow has ignore lists which let you put a file called .stow-local-ignore at the top of your source tree. In that, you could put \.scripts to have stow ignore that directory and not link it into the target tree.
```

[Using GNU Stow to manage your dotfiles](https://gist.github.com/andreibosco/cb8506780d0942a712fc)

[How to use GNU Stow to manage programs installed from source and dotfiles - LinuxConfig.org](https://linuxconfig.org/how-to-use-gnu-stow-to-manage-programs-installed-from-source-and-dotfiles)

[Bash scripting Tutorial - LinuxConfig.org](https://linuxconfig.org/bash-scripting-tutorial)

[GNU Stow - Dotfiles Configuration Manager - Linux CLI - YouTube](https://www.youtube.com/watch?v=zhdO46oqeRw)

[256 Colors - Cheat Sheet - Xterm, HEX, RGB, HSL](https://jonasjacek.github.io/colors/)

It is good idea to add
Code:

Xft.dpi:                                96
Xft.autohint:                           0
Xft.antialias:                          1
Xft.hinting:                            1
Xft.rgba:                               rgb
Xft.hintstyle:                          hintslight
Xft.lcdfilter:                          lcddefault

to ~/.Xdefaults. Then add xrdb -merge ~/.Xdefaults to your X session startup script.
This emulates usage of such tools like mate-settings-daemon ot gnome-settings-daemon.
The fonts of all your Qt, GTK and others applications will be always resized to 96dpi and will be nicer.

[webpro/awesome-dotfiles: A curated list of dotfiles resources.](https://github.com/webpro/awesome-dotfiles)

[MultiCD](https://multicd.us/)

`dd status=progress`

[Permanently authenticating with Git repositories - Atlassian Documentation](https://confluence.atlassian.com/bitbucketserver/permanently-authenticating-with-git-repositories-776639846.html)

`criar .netrc`

[Pos Install Arch Linux + i3 + Polybar + Pywal - YouTube](https://www.youtube.com/watch?v=DdJb2N8twbU)

[Instalando e configurando o i3WM no Ubuntu Minimal - YouTube](https://www.youtube.com/watch?v=z5vtjmnGBKQ)

[mpv.io](https://mpv.io/manual/master/)

`volume=50`
`window-scale=0.5`

[Customizing Your Terminal: Adding Color and Information to Your Prompt](https://www.youtube.com/watch?v=LXgXV7YmSiU)

[flipsidecreations/dotfiles: Lawrence Systems Dot Files](https://github.com/flipsidecreations/dotfiles)
>PS1 muito cool

[LearnLinux.tv - YouTube](https://www.youtube.com/user/JtheLinuxguy/playlists)
>muito bom, ubuntu server

[Shell Scripting Tutorial - YouTube](https://www.youtube.com/watch?v=hwrnmQumtPw&list=PLs9-H7fgc6todzrEHPfU4OXCmw8XaZI6k)

[mpv - Gentoo Wiki](https://wiki.gentoo.org/wiki/Mpv)
```
# Always allow seeking, e.g. allow seeking within a local cache of HTTP stream
force-seekable=yes
# Always open a video window even with no video
force-window=yes
# Don't exit when the end of playlist is reached
keep-open=yes
# Always save the current playback position on exit
save-position-on-quit=yes
```
[mpv-config/mpv.conf at master · Argon-/mpv-config](https://github.com/Argon-/mpv-config/blob/master/mpv.conf)

[base16-builder/base16-builder: Base16 Builder is a nimble command-line tool that generates themes for your favourite programs.](https://github.com/base16-builder/base16-builder)

[xterm - Xresources Settings & DropDown Terminal - Linux GUI - YouTube](https://www.youtube.com/watch?v=mAUQsNUnk9I)

[Oracle just killed Solaris/SPARC/ZFS teams ... | The FreeBSD Forums](https://forums.freebsd.org/threads/oracle-just-killed-solaris-sparc-zfs-teams.62320/)

**reddit alternativas**

https://voat.co

https://raddle.me

https://saidit.net

https://notabug.io

https://poal.co
---
[Repair Manuals for Every Thing - iFixit](https://www.ifixit.com/Guide)

[ManualsLib - Makes it easy to find manuals online!](https://www.manualslib.com/)

---
[[bspwm] - wpgtk v5.8.0 / did I mention GTK+ live reload? : unixporn](https://old.reddit.com/r/unixporn/comments/9yj03g/bspwm_wpgtk_v580_did_i_mention_gtk_live_reload/)

[deviantfero/wpgtk: a colorscheme, wallpaper and template manager for *nix](https://github.com/deviantfero/wpgtk)

![](https://camo.githubusercontent.com/fe3c782f059b754fb24fbd82be44d8dd3fe34b57/68747470733a2f2f692e696d6775722e636f6d2f5576566f6e756e2e676966)

[Home · deviantfero/wpgtk Wiki](https://github.com/deviantfero/wpgtk/wiki)

[how to: customize GNU/linux with wpgtk 1/3 - YouTube](https://www.youtube.com/watch?v=jmY5NEPI4RM)

https://addons.mozilla.org/en-US/firefox/addon/unload-tabs/

https://addons.mozilla.org/en-US/firefox/addon/auto-tab-discard/

---
[tmux — Real Estate Agent for Your Computer – DoomHammer’s Toolbox – Medium](https://medium.com/doomhammers-toolbox/tmux-real-estate-agent-for-your-computer-257444d4ac34)

[Tmux Plugin Manager](https://github.com/tmux-plugins/tpm)

[tmux-resurrect](https://github.com/tmux-plugins/tmux-resurrect)

[tmux-continuum](https://github.com/tmux-plugins/tmux-continuum)

[Tmux Pomodoro](https://github.com/justincampbell/tmux-pomodoro)

[Tmux Man](https://github.com/knakayama/tmux-man)

**[rothgar/awesome-tmux: A list of awesome resources for tmux](https://github.com/rothgar/awesome-tmux)**

[Clear firefox internal database at once to boost performance : commandline](https://old.reddit.com/r/commandline/comments/9y3imz/clear_firefox_internal_database_at_once_to_boost/)

`for a in *.sqlite; do /usr/bin/sqlite3 $a vacuum; done `

---
**gnu screen**

```
termcapinfo xterm* G0:is=\E[?4l\E>:ti@:te@
termcapinfo linux me=\E[m:AX
#termcapinfo xterm* ti@:te@
startup_message off
vbell off
autodetach on
altscreen on
shelltitle "$ |bash"
defscrollback 10000
defutf8 on
nonblock on
hardstatus alwayslastline
hardstatus string '%{gk}[ %{G}%H %{g}][%= %{wk}%?%-Lw%?%{=b kR}(%{W}%n*%f %t%?(%u)%?%{=b kR})%{= kw}%?%+Lw%?%?%= %{g}][%{Y}%l%{g}]%{=b C}[ %m/%d %c %D ]%{W}%= %{d}[%{=b G}%1`] [%{=b Y}%2`][%{=b B}%3`] [%{=b R}%4`] [%{=b M}%5`] [%{=b C}%6`]'
```

[firecat53/keepmenu: Dmenu/Rofi frontend for Keepass databases](https://github.com/firecat53/keepmenu)

[dbcli/pgcli: Postgres CLI with autocompletion and syntax highlighting](https://github.com/dbcli/pgcli)

[alebcay/awesome-shell: A curated list of awesome command-line frameworks, toolkits, guides and gizmos. Inspired by awesome-php.](https://github.com/alebcay/awesome-shell)

Calculator: https://github.com/jarun/bcal

task [https://taskwarrior.org/]

cmus [https://cmus.github.io/]

https://www.lesbonscomptes.com/recoll/ -- Index and search the contents and metadata of (pdf, word, etc) documents

[agermanidis/autosub: Command-line utility for auto-generating subtitles for any video file](https://github.com/agermanidis/autosub)

like ncdu - 'du -k --max-depth=2 * | sort -rn | head'

https://newsboat.org/ Newsboat, fantastic RSS reader, built on top of newsbeuter.

http://www.mutt.org/ Mutt for email of course.

https://vifm.info/ Vifm file manager, I am using it for everything, not having any other file manager on my system.

https://github.com/pimutils/khal Khal for calendar.

https://github.com/scheibler/khard/ Khard for contacts.

https://github.com/pimutils/vdirsyncer Vdirsyncer to sync calendar and contacts with any web calendar service. 

![](https://imgcdn.maketecheasier.com/2017/05/terminalsexy.jpg)

[How to Customise and Pimp Your Bash Prompt in Linux - Make Tech Easier](https://www.maketecheasier.com/customise-bash-prompt-linux/)

[Making The Linux Command Line A Little Friendlier - Make Tech Easier](https://www.maketecheasier.com/making-the-linux-command-line-a-little-friendlier/)

[Solarized](https://ethanschoonover.com/solarized/)

[base16](http://chriskempson.com/projects/base16/)

[morhetz/gruvbox: Retro groove color scheme for Vim](https://github.com/morhetz/gruvbox)

[jesseduffield/lazygit: simple terminal UI for git commands](https://github.com/jesseduffield/lazygit)

[How to find minimalist programs](http://lukesmith.xyz/blog/how-to-find-minimalist-programs.html)

[True Colour (16 million colours) support in various terminal applications and terminals](https://gist.github.com/XVilka/8346728)

[Inconsolation | Adventures with lightweight and minimalist software for Linux](https://inconsolation.wordpress.com/)

[Motho ke motho ka botho | K.Mandla's blog of Linux experiences](https://kmandla.wordpress.com/)

[LinuxCommand.org: Tips, News And Rants: Project: Building An All-Text Linux Workstation - Part 1](http://lcorg.blogspot.com/2009/02/project-building-all-text-linux.html)

[Howto: Find an old computer | Motho ke motho ka botho](https://kmandla.wordpress.com/2010/10/30/howto-find-an-old-computer/)

[#rice - list o' resources](https://rizonrice.github.io/resources)

[mbadolato/iTerm2-Color-Schemes: Over 175 terminal color schemes/themes for iTerm/iTerm2 (with ports to Terminal, Konsole, PuTTY, Xresources, XRDB, Remina, Termite, XFCE, Tilda, and Terminator)](https://github.com/mbadolato/iTerm2-Color-Schemes)

[slomkowski/bash-full-of-colors: Advanced .bashrc and .bash_profile coming together with colorful output.](https://github.com/slomkowski/bash-full-of-colors)

[base16-builder/base16-builder: Base16 Builder is a nimble command-line tool that generates themes for your favourite programs.](https://github.com/base16-builder/base16-builder)

[alebcay/awesome-shell: A curated list of awesome command-line frameworks, toolkits, guides and gizmos. Inspired by awesome-php.](https://github.com/alebcay/awesome-shell)

[dbcli/pgcli: Postgres CLI with autocompletion and syntax highlighting](https://github.com/dbcli/pgcli)

[SQLite tutorial - the sqlite3 command line tool](http://zetcode.com/db/sqlite/tool/)

[A Minimalist Guide to SQLite](https://tech.marksblogg.com/sqlite3-tutorial-and-guide.html)

[The Power to Serve – FreeBSD Power Management | 𝚟𝚎𝚛𝚖𝚊𝚍𝚎𝚗](https://vermaden.wordpress.com/2018/11/28/the-power-to-serve-freebsd-power-management/)

[Making Websites with R Markdown and blogdown](https://slides.yihui.name/2017-rstudio-webinar-blogdown-Yihui-Xie.html#1)

[Tutorial: Urxvt: transparency](https://ctkarch.org/documentation/tutorials/tuto.php?page=urxvt-transpa.xml&en)

```
- For real transparency (composite):

urxvt*depth: 32
urxvt*background: rgba:0000/0000/0200/c800

- For fake transparency:

urxvt*transparent: true
urxvt*shading: 30
```
![](https://raw.githubusercontent.com/addy-dclxvi/almighty-dotfiles/master/preview-obmenu.jpg)

[GitHub - addy-dclxvi/almighty-dotfiles: A dump repository of my dotfiles since the first time I learned ricing. So everything is really messy here.](https://github.com/addy-dclxvi/almighty-dotfiles)

- [The Lazy Man's Guide to Ricing Linux (WM-i3)](https://sinister.ly/Thread-Tutorial-The-Lazy-Man-s-Guide-to-Ricing-Linux-WM-i3)

```
This basically consists of putting the config files in the correct places. There are way too many config files for me to go over every single one, but here's my layout so that you have some kind of reference:

/home/insidious
.Xresources
.xinitrc
.vimrc
.zshrc
.weechat -> weechat.conf buffers.conf

/home/insidious/.config:
i3 -> config, i3blocks.conf
compton.conf
neofetch -> config
ranger -> rc.conf

/home/insidious/.scripts
all my scripts for i3blocks
```

>General Tips + Tricks:
install pulseaudio-ctl to control your volume
install playerctl for displaying different information about

>make sure to start up your programs correctly in .xinitrc or your i3 configuration.


>fonts that support powerline configs: https://github.com/powerline/fonts
infinality fonts-improved font rendering: https://bohoomil.com/
Oh-my-zsh for great and useful terminal themes/plugins: https://github.com/robbyrussell/oh-my-zsh

>Some dotfiles I used (credit to Alex Booker + mbellgb + hermes2xgreat):
https://github.com/alexbooker/dotfiles/tree/ubuntu
https://gist.github.com/mbellgb/d7ea9857...c9409631eb
https://github.com/hermes2xgreat/i3.neon.space

>My Dotfiles:
https://github.com/InsidiousMind

![](https://thumbs.gfycat.com/KaleidoscopicPleasantAmmonite-size_restricted.gif)

- [Coding blog | Protesilaos Stavrou](https://protesilaos.com/codelog/)
- [Prot16 themes for XFCE4 Terminal | Protesilaos Stavrou](https://protesilaos.com/codelog/prot16-xfce4-terminal/)
- [Prot16 syntax themes | Protesilaos Stavrou](https://protesilaos.com/schemes/)
- [Now using Vim without plugins | Protesilaos Stavrou](https://protesilaos.com/codelog/2018-11-24-vim-no-plugins/)
- [How to: BSPWM on Debian Sid | Protesilaos Stavrou](https://protesilaos.com/codelog/how-to-bspwm-debian-sid/)

```
# essentials
sudo apt install git stow curl scrot feh materia-gtk-theme rxvt-unicode bspwm suckless-tools sxhkd xbacklight compton dunst libnotify-bin rsync i3lock lxappearance

# essentials + extras
sudo apt install git stow curl qtpass fonts-roboto fonts-hack-ttf neomutt abook ranger newsboat scrot feh materia-gtk-theme rxvt-unicode mpd mpc ncmpcpp bspwm suckless-tools sxhkd xbacklight compton dunst mpv youtube-dl imagemagick libnotify-bin taskwarrior w3m zathura firefox thunderbird redshift dtrx rsync i3lock lxappearance fonts-font-awesome
```

>mint theme

```
# Get the source files
git clone https://github.com/linuxmint/mint-y-icons.git --depth 1

# Enter the mint-y-icons directory
cd mint-y-icons

# Sync the source files to the system (makes the icons available to all users) 
sudo rsync -avzr usr/share/icons/* /usr/share/icons/
```

>gnu stow

```
# switch your current directory to my dotfiles
cd ~/dotfiles-prot

# use stow to create symlinks
# all parts of the working environment go to their right place
# here are my essentials
stow bin bspwm cli-tools colours extra fonts gtk shell polybar vim xorg music
```
>newsboat

```
# Filters
# =======

# What goes after `query:` is the text that newsboat displays
"query:Blogs:tags # \"Blogs\""
"query:Git Packages:tags # \"Packages\""

"query:Unread Articles:unread = \"yes\""
```

- [Manage dotfiles with GNU Stow | Protesilaos Stavrou](https://protesilaos.com/codelog/gnu-stow-dotfiles/)
- [sorin-ionescu/prezto: The configuration framework for Zsh](https://github.com/sorin-ionescu/prezto)
- [Protesilaos Stavrou / dotfiles · GitLab](https://gitlab.com/protesilaos/dotfiles)
- [Today I learned: mpv for online video streaming | Protesilaos Stavrou](https://protesilaos.com/codelog/til-mpv-streaming/)

```
# Templates
https://www.youtube.com/feeds/videos.xml?user=THE-USERNAME
https://www.youtube.com/feeds/videos.xml?channel_id=THE-ID

# Example with my channel's actual url (last part is the id)
https://www.youtube.com/channel/UC0uTPqBCFIpZxlz_Lv1tk_g

# Example with my channel's RSS feed
https://www.youtube.com/feeds/videos.xml?channel_id=UC0uTPqBCFIpZxlz_Lv1tk_g
```

- [arch linux for dummies · jieverson/dotfiles Wiki](https://github.com/jieverson/dotfiles/wiki/arch-linux-for-dummies)
- [bspwm for dummies · windelicato/dotfiles Wiki](https://github.com/windelicato/dotfiles/wiki/bspwm-for-dummies)

#### bitchute

```
$ url="$(curl -s https://www.bitchute.com/video/DFCm-_K25M0/ | grep -Eoi '<source [^>]+>' | grep -Eo 'src="[^\"]+"' | grep -Eo '(http|https)://[^"]+')"; mpv --vo=opengl,drm,tct,caca --ao=alsa,pulse "$url"
```

[FreeBSD 12 released: Here is how to upgrade FreeBSD 11 to 12 - nixCraft](https://www.cyberciti.biz/open-source/freebsd-12-released-here-is-how-to-upgrade-freebsd/)

[View log files in Ubuntu Linux - nixCraft](https://www.cyberciti.biz/faq/ubuntu-linux-gnome-system-log-viewer/)

[Welcome to ArchLabs’ Linux Documentation! — ArchLabs Linux Documentation 0.0.9 documentation](https://archlabslinux.gitlab.io/docs/)

### gnu stow

[GNU Stow - Dotfiles Configuration Manager - Linux CLI - YouTube](https://www.youtube.com/watch?v=zhdO46oqeRw)

```
stow -v -t ~/folder_destino folder_dotfiles

$ stow -v -t ~/.config newsbeuter                                                        
LINK: config => ../../../lusitania/projectosgit/t430mxlinux/dotfiles/dmwm/.config/newsbeuter/config
LINK: urls => ../../../lusitania/projectosgit/t430mxlinux/dotfiles/dmwm/.config/newsbeuter/urls
rik@flatearth:/lusitania/projectosgit/t430mxlinux/dotfiles/dmwm/.config

> para unlink acrescentar -D
```
[Vim screencast #63: Dotfiles - YouTube](https://www.youtube.com/watch?v=__0Dquj7y9g)

[Managing Dotfiles With GNU Stow - Jack Baty](https://www.baty.net/2018/managing-dotfiles-with-gnu-stow/)

[Managing dotfiles using GNU Stow](https://www.bharatkalluri.in/post/manage-dotfiles-using-stow/)

[Managing dotfiles with GNU stow - Alex Pearce](https://alexpearce.me/2016/02/managing-dotfiles-with-stow/)

[Protesilaos Stavrou / dotfiles · GitLab](https://gitlab.com/protesilaos/dotfiles)

### arch linux install

[Arch Install Por Ike Santos - Pastebin.com](https://pastebin.com/YWM9eXL4)

```
Arch Linux Install Por : Ike Santos Update : 10/10/2018
 
1 :fdisk /dev/sda (opcional)-   loadkeys pt-latin1
 
2 :cfdisk (criar duas partiçoes : sda2 Swap 2 gb : sda1 o resto do disco)
 
3 :mkfs.ext4 /dev/sda1
 
4 :mkswap /dev/sda2
 
5 :swapon /dev/sda2
 
6 :mount /dev/sda1 /mnt
 
6.1 : pacman -Sy reflector
 
6.2 : reflector --verbose --latest 5 --sort rate --save /etc/pacman.d/mirrorlist
 
6.3 : pacman -Syy
 
7 :pacstrap /mnt base
 
8 :genfstab -U /mnt >> /mnt/etc/fstab
 
9 :arch-chroot /mnt
 
10 ;ln -sf /usr/share/zoneinfo/Portugal/Europe /etc/localtime
 
11 :hwclock --systohc
 
12 :nano /etc/locale.gen  (descomentar pt_pt utf8)
 
13 :locale-gen
 
14 :nano /etc/locale.conf  (colocar) LANG=pt_PT.UTF-8
 
15 :pacman -Sy networkmanager sudo
 
16 :nano /etc/hostname (colocar nome do user ) (ike)
 
17:mkinitcpio -p linux
 
18 :passwd    (password de root)
 
19 :pacman -Sy grub
 
20 :grub-install /dev/sda
 
21 :grub-mkconfig -o /boot/grub/grub.cfg
 
22 :exit
 
23 : reboot
 
----------------------------------------------------------------------------------
 
Depois de instalaçao
 
Loguin : root + password
 
0.1 :  systemctl start NetworkManager.service
 
0.2 :  systemctl enable NetworkManager.service
 
 
1 : useradd -m -G wheel -s /bin/bash ike
 
2 : passwd ike
 
3 : visudo (descomentar) %wheel ALL=(ALL) ALL             (:x para sair de visudo)
 
4 : pacman -Syy  xorg xorg-server xfce4 xfce4-goodies pulseaudio pulseaudio-alsa lxdm xf86-video-nouveau  
 
5 : sudo systemctl enable lxdm.service
 
6 : (opcional - codecs e apps ) pacman -S smplayer lxmusic pinta chromium kodi pavucontrol xarchiver  gnome-system-monitor min vlc simplescreenrecorder a52dec faac faad2 flac jasper lame libdca libdv libmad libmpeg2 libtheora libvorbis libxv wavpack x264 xvidcore gst-plugins-base gst-plugins-base-libs gst-plugins-good gst-plugins-bad gst-plugins-ugly flashplugin libdvdcss libdvdread libdvdnav gecko-mediaplayer dvd+rw-tools dvdauthor dvgrab cdrdao zlib p7zip unzip zip zziplib unrar gvfs base-devel os-prober ntfs-3g
 
7 : Reboot

--------------------------------------------------------------------------------------------
Já em modo Grafico


1 :  Habilitar Multilib - 

sudo mousepad /etc/pacman.conf

Uncoment 

[multilib]
Include = /etc/pacman.d/mirrorlist

2 : Instalar trizen 

sudo pacman -S git 

git clone https://aur.archlinux.org/trizen.git
cd trizen
makepkg -si


3 : Instalar Virtualbox

sudo pacman -S virtualbox virtualbox-host-dkms linux-headers

trizen  virtualbox-ext-oracle

#Iniciar Modulos

sudo modprobe vboxdrv

4 :   Auto loguin lxdm

sudo mousepad /etc/lxdm/lxdm.conf


[base]
## uncomment (ficheiro original)
# autologin=dgod

to this

[base] (ficheiro final )
## 
autologin=ike
```

[Installation guide (Português) - ArchWiki](https://wiki.archlinux.org/index.php/Installation_guide_(Portugu%C3%AAs))

[Aprenda a instalar o novo ArchLinux passo a passo](https://pplware.sapo.pt/tutoriais/aprenda-instalar-novo-archlinux-passo-passo/)

[Instalando o Arch Linux! – Blog do Gio](https://oblogdogio.com/arch-linux/instalando-o-archlinux/)

```
Instalando Codecs:
# pacman -S gstreamer0.10 gstreamer0.10-plugins gstreamer0.10-base gstreamer0.10-good gstreamer0.10-python gstreamer0.10-ugly ffmpeg

Utilidades

#pacman -S tar gzip bzip2 unzip unrar p7zip gparted filezilla vim vlc skype firefox chromium flashplugin rhythmbox transmission-cli transmission-gtk 
```

[ArchLinux – Como instalar sem espinhas (Parte 1) - Pplware](https://pplware.sapo.pt/linux/archlinux-como-instalar-sem-espinhas-parte-1/)

[ArchLinux – Como instalar sem espinhas (Parte 2) - Pplware](https://pplware.sapo.pt/linux/archlinux-como-instalar-sem-espinhas-parte-2/)

[Linux console/Keyboard configuration (Português) - ArchWiki](https://wiki.archlinux.org/index.php/Linux_console/Keyboard_configuration_(Portugu%C3%AAs))

[powerline/fonts: Patched fonts for Powerline users.](https://github.com/powerline/fonts)

[installing fun stuff for the terminal on ArcoLinux | Arcolinux.com](https://arcolinux.com/installing-fun-stuff-for-the-terminal-on-arcolinux/)

[How to completely destroy the content of your disk and start installing with a clean slate | Arcolinux.com](https://arcolinux.com/how-to-completely-destroy-the-content-of-your-disk-and-start-installing-with-a-clean-slate/)

```
wipefs -a /dev/sda
sgdisk -Z /dev/sda
```

[Mapping keys in Vim - Tutorial (Part 1) | Vim Tips Wiki | FANDOM powered by Wikia](http://vim.wikia.com/wiki/Mapping_keys_in_Vim_-_Tutorial_%28Part_1%29)

#### arcolinux

[[INFO] What is ArcoLinux, ArcoLinuxD and ArcoLinuxB? - ArcoLinux & ArcoLinuxD Forum](https://arcolinuxforum.com/viewtopic.php?f=26&t=23)

[ArcoLinux download | SourceForge.net](https://sourceforge.net/projects/arcolinux/)

>Phase 1 : install ArcoLinux and learn to use Xfce, Openbox and i3

>Phase 2 : install ArcoLinuxD and learn to install just Xfce or Openbox or i3 and use it

>Phase 3 : install ArcoLinuxD and learn to install Awesome, Budgie, Cinnamon, Gnome, Mate, ... and learn how to use it

>Phase 4 : Build your own iso on ArcoLinux or ArcoLinuxD iso - personal touch

>Phase 5 : install Arch Linux and follow the Arch wiki installation guide

>Phase 6 : build your own iso from scratch - how do we even start making a brand new iso/distribution

>https://arcolinux.info
https://arcolinux.com
https://arcolinuxd.com
https://arcolinuxforum.co

[ArchMerge evolves into ArcoLinux | ERiK DuBoiS](https://erikdubois.be/archmerge-evolves-arcolinux/)

![](https://erikdubois.be/wp-content/uploads/2018/06/learning-curve-byoi-v5.png)

[installing fun stuff for the terminal on ArcoLinux | Arcolinux.com](https://arcolinux.com/installing-fun-stuff-for-the-terminal-on-arcolinux/)

[The 7 step installation guide for ArcoLinux | Arcolinux.com](https://arcolinux.com/the-7-step-installation-guide-for-arcolinux/)

[What to do after a clean installation of any ArcoLinux | Arcolinux.com](https://arcolinux.com/what-to-do-after-a-clean-installation-of-any-arcolinux/)

[themix-project/oomox-gtk-theme: Oomox-gtk-theme is a fork of Numix-gtk-theme. It is used in Oomox app.](https://github.com/themix-project/oomox-gtk-theme)

[themix-project/oomox: Graphical application for generating different color variations of a Arc, Materia and Oomox themes (GTK2, GTK3 and others), Archdroid, Gnome-Colors and Numix icons, and terminal palette.](https://github.com/themix-project/oomox)

[arcolinux](https://github.com/arcolinux)

[arcolinuxd](https://github.com/arcolinuxd)

[ArcoLinuxB Community Editions - Browse /bspwm at SourceForge.net](https://sourceforge.net/projects/arcolinux-community-editions/files/bspwm/)

`sudo localectl set-locale LANG=“en_US.UTF-8”`

```
echo LANG=pt_BR.UTF-8 > /etc/locale.conf
export LANG=pt_BR.UTF-8
```

[Arch Linux – Instalação e Pós-Instalação do Início ao Fim – Nova Mídia | Clécio Oliveira](https://cleciooliveira.eti.br/blog/2013/03/20/arch-linux-instalacao-e-pos-instalacao-do-inicio-ao-fim-nova-midia/)

[Linux dicas e suporte: Instalação do Arch Linux](https://linuxdicasesuporte.blogspot.com/2017/04/instalacao-do-arch-linux.html)

[Sup3r-Us3r/Arch-Install: Complete installation of Arch Linux](https://github.com/Sup3r-Us3r/Arch-Install)

[Telinkrin- Arrongin themes - www.opendesktop.org](https://www.opendesktop.org/p/1215199/)

-nice dotfiles
[Files - dotfiles - Configuration files for Linux/Unix workspace](https://git.notthebe.ee/dotfiles/)

[cdown/clipmenu: Clipboard management using dmenu](https://github.com/cdown/clipmenu)

[rudyghill/st: My fork of suckless terminal (st).](https://github.com/rudyghill/st)

![](https://preview.redd.it/b6jk0ct902821.png?width=1024&auto=webp&s=27ed969b22f9b1bee3117a942d737ec2f4175bb5)

[[bspwm] Keeping it simple : unixporn](https://old.reddit.com/r/unixporn/comments/abw4qg/bspwm_keeping_it_simple/)

What are those colored borders around your terminal?
```
bspc config focused_border_color "#CC0000" 
bspc config normal_border_color "#4c7899"
```

If you are on Linux, i915 driver is supplied via mesa package. If you are on FreeBSD, i915 is supplied via drm-kmod.

[Derek Taylor / dotfiles · GitLab](https://gitlab.com/dwt1/dotfiles)

[GitHub - AuditeMarlow/base16-manager: A command line tool to install base16 templates and set themes globally.](https://github.com/AuditeMarlow/base16-manager)

[Files · master · John Allbritten / dotfiles · GitLab](https://gitlab.com/jallbrit/dotfiles/tree/master)

[Manage Your Dotfiles With Style! - YouTube](https://www.youtube.com/watch?v=MJBVA4LeJKA)

[GitHub - tijn/awesome-password-store: A collection of awesome pass extensions and interfaces (for zx2c4's pass)](https://github.com/tijn/awesome-password-store)

>compton.conf
```
shadow = true;
shadow-radius = 12;
shadow-opacity = 0.3
```

[ronilaukkarinen/weed: Heavily Xchat inspired beautiful irssi theme.](https://github.com/ronilaukkarinen/weed)

[The journey of leaving Facebookistan : AntiFacebook](https://old.reddit.com/r/AntiFacebook/comments/9n94u5/the_journey_of_leaving_facebookistan/)

[3adnanK/Focus: Mix sounds to make the best environment for you](https://github.com/3adnanK/Focus)

[www.WaveEvents.com - Close Program Wav Files](https://waveevents.com/MyFilez/closewavs.html)

[DAVE'S WAVS](http://pro8dave.tripod.com/wavs.html)

[Base16 Themix Tutorial](https://gist.github.com/actionless/f9ad9e5ab9eac414dac8a3392beb3ad5)

[VivaCaligula/DOTFILES: caligula@rome dotfiles](https://github.com/VivaCaligula/DOTFILES)

[bolimage/Ultimate-Maia-Icons: Blue, Green, Brown, Orange, Grey, Red, Black, Violet folders icon themes for Plasma and Gnome.](https://github.com/bolimage/Ultimate-Maia-Icons)

[Screenshots · Issue #1395 · awesomeWM/awesome](https://github.com/awesomeWM/awesome/issues/1395)

[ddnexus/equilux-theme: A Material Design-like theme for GNOME/GTK+ based desktop environments.](https://github.com/ddnexus/equilux-theme)

[voidpin/awesome-wm-netbsd: Configuration files for awesome wm](https://github.com/voidpin/awesome-wm-netbsd)

#### get console font info

`fc-match monospace`
>DejaVuSansMono.ttf: "DejaVu Sans Mono" "Book"

>I just tried it. Seems to be the same for me. But i use bash in vi-mode and nvim for text editing so I didn't notice it until now.
Arch wiki says this: Add the following to ~/.inputrc or /etc/inputrc if Delete is not working properly in some applications:

`set enable-keypad on`

https://wiki.archlinux.org/index.php/St

[Is there any way to minimize/maximize windows? : bspwm](https://old.reddit.com/r/bspwm/comments/99xzae/is_there_any_way_to_minimizemaximize_windows/)

```
# alternate between the tiled and monocle layout
super + m
    bspc desktop -l next
```
>You can hide a window with bspc node -g hidden and then show them with bspc node {,$(bspc query -N -n .hidden | tail -n1)} -g hidden=off

[bspwm for dummies · windelicato/dotfiles Wiki](https://github.com/windelicato/dotfiles/wiki/bspwm-for-dummies)

[baskerville/bspwm: A tiling window manager based on binary space partitioning](https://github.com/baskerville/bspwm)

[Resizing all terminal windows together? : bspwm](https://old.reddit.com/r/bspwm/comments/9mlhkk/resizing_all_terminal_windows_together/)
> mudar os gaps

```
# adjust gap size
alt + {minus,equal}
bspc config window_gap $((\bspc config window_gap` {-,+} 20))`
```

```
## super & mouse scroll

# Focused desktop window gap
super + button{4,5}
    bspc config -d focused window_gap $((`bspc config -d focused window_gap` {-,+} 2 ))

# Global window gaps
super + ctrl + button{4,5}
    bspc config window_gap $(( $(bspc config window_gap) {-,+} 2 ))
```
[Any way to make a programs secondary windows floating? : bspwm](https://old.reddit.com/r/bspwm/comments/9mwjt4/any_way_to_make_a_programs_secondary_windows/)

```
bspc rule -a Firefox state=floating
bspc rule -a Firefox:Navigator state=tiled
```
>because the main window has a secondary class. But if you're looking for a general solution many other applications usually have only one WM_CLASS

>For Firefox, you can just check if WM_WINDOW_ROLE is "browser" in external_rules and if it isn't, set it to floating.

>exemplo bspwmrc
```
pkill compton
compton -b &

nm-applet &

pkill sxhkd
sxhkd &

pkill redshift
redshift &

nitrogen --restore &

$HOME/.config/polybar/launch.sh
```
[Smart gaps? : bspwm](https://old.reddit.com/r/bspwm/comments/9q7oo8/smart_gaps/)

```
bspc config single_monocle true
bspc config gapless_monocle true
```
[[SXHKD & BSPWM] Strange key binding : bspwm](https://old.reddit.com/r/bspwm/comments/9sgulc/sxhkd_bspwm_strange_key_binding/)

>There's a keybind in your 'sxhkdrc' that is causing the behaviour you're describing. The section you need to modify is:

`super + {_,shift + q}`

to

`super + {_,shift + }q`

[Youtube video in fullscreen tiled mode : bspwm](https://old.reddit.com/r/bspwm/comments/a4ju19/youtube_video_in_fullscreen_tiled_mode/)

[AaReH.webm](https://u.teknik.io/AaReH.webm)

>I just ran across the same issue. It works for me with Firefox if I enable the **full-screen-api.ignore-widgets** option

>have you checked that the bspwm option **ignore_ewmh_fullscreen** is set to false?

![](https://i.redd.it/rh3n3dxby8fy.png)

[[bspwm + polybar] Trying to get a modern look : unixporn](https://www.reddit.com/r/unixporn/comments/5tffxu/bspwm_polybar_trying_to_get_a_modern_look/ddrsjhk/?st=j00lxf9o&sh=5ee6a7d4&utm_source=reddit&utm_medium=usertext&utm_name=unixporn&utm_content=t1_denk2ws)

[rudyghill/st: My fork of suckless terminal (st).](https://github.com/rudyghill/st)

* transparency
* copy to clipboard
* vertcenter
* scrollback with keyboard
* scrollback with mouse
* external pipe

- [Debuggex: Online visual regex tester. JavaScript, Python, and PCRE.](https://www.debuggex.com/)

- [How to install virtualbox 6 on W10 and set the correct settings to install ArcoLinux in virtualbox | Arcolinux.com](https://arcolinux.com/how-to-install-virtualbox-6-on-w10-and-set-the-correct-settings-to-install-arcolinux-in-virtualbox/)

- [Pywal - Void Linux Wiki](https://wiki.voidlinux.org/Pywal)
- [Polybar - Void Linux Wiki](https://wiki.voidlinux.org/Polybar)

- [OpenBSD Jumpstart](http://www.openbsdjumpstart.org/#/)

- [virtualization - Is there something like "VirtualBox Guest Additions" for QEMU/KVM? - Ask Ubuntu](https://askubuntu.com/questions/819773/is-there-something-like-virtualbox-guest-additions-for-qemu-kvm)

>Yes, the SPICE guest additions
http://www.spice-space.org/download.html

- [base16](http://chriskempson.com/projects/base16/)


>Colors base00 to base07 are typically variations of a shade and run from darkest to lightest. These colors are used for foreground and background, status bars, line highlighting and such. Colors base08 to base0F are typically individual colors used for types, operators, names and variables. In order to create a dark theme, colors base00 to base07 should span from dark to light. For a light theme, these colours should span from light to dark.

```
    base00 - Default Background
    base01 - Lighter Background (Used for status bars)
    base02 - Selection Background
    base03 - Comments, Invisibles, Line Highlighting
    base04 - Dark Foreground (Used for status bars)
    base05 - Default Foreground, Caret, Delimiters, Operators
    base06 - Light Foreground (Not often used)
    base07 - Light Background (Not often used)
    base08 - Variables, XML Tags, Markup Link Text, Markup Lists, Diff Deleted
    base09 - Integers, Boolean, Constants, XML Attributes, Markup Link Url
    base0A - Classes, Markup Bold, Search Text Background
    base0B - Strings, Inherited Class, Markup Code, Diff Inserted
    base0C - Support, Regular Expressions, Escape Characters, Markup Quotes
    base0D - Functions, Methods, Attribute IDs, Headings
    base0E - Keywords, Storage, Selector, Markup Italic, Diff Changed
    base0F - Deprecated, Opening/Closing Embedded Language Tags, e.g. <?php ?>
```

![](https://kkovacs.eu/v/1464120111/img/terminal-tools-screenshots/dstat_screenshot.png)

- [Cool, but obscure unix tools :: Software architect Kristof Kovacs](https://kkovacs.eu/cool-but-obscure-unix-tools)
- [Index 0-K | Inconsolation](https://inconsolation.wordpress.com/index/)
- [Motho ke motho ka botho | K.Mandla's blog of Linux experiences](https://kmandla.wordpress.com/)

#abrir youtube links no browser com vimium e mpv

[Watching Youtube Videos with MPV Youtube dl Vimium on Linux - YouTube](https://www.youtube.com/watch?v=FsQuGplQvrw)

# cheat sheet curl
- [GitHub - chubin/cheat.sh: the only cheat sheet you need](https://github.com/chubin/cheat.sh)

- [How to: Linux Kill and Logout Users - nixCraft](https://www.cyberciti.biz/tips/howto-linux-kill-and-logout-users.html)

>There is a package called procps. It includes various useful and nifty utilities. One of such utility is skill which is responsible to send a signal to users and process such as:
Halt user terminal; Kill user and logout

.aliases

```
# Enable aliases to be sudo’ed
alias sudo='sudo '
```

.profile

```
#Git auto-complete
if [ -f ~/.git-completion.bash ]; then
    source ~/.git-completion.bash
fi
```

#multiboot
- [netboot.xyz :: netboot.xyz](https://netboot.xyz/)
- [HackMD - Collaborative markdown notes](https://hackmd.io/)

- [intika/Librefox: Librefox: Firefox with privacy enhancements](https://github.com/intika/Librefox#features)
- [bash Cookbook - pdf - Free IT eBooks Download](https://www.allitebooks.com/bash-cookbook/)

- [Is there a way to force enable Reader View in Firefox on pages where the icon doesn't appear? - Super User](https://superuser.com/questions/1113362/is-there-a-way-to-force-enable-reader-view-in-firefox-on-pages-where-the-icon-do)
>criar directoria `chrome` no profile do user e colocar o `userContent.css`

- [jarun/Buku: Browser-independent bookmark manager](https://github.com/jarun/Buku)

- [The world after systemd](https://the-world-after-systemd.ungleich.ch/)
- [ungleich blog - Linux distros without systemd](https://ungleich.ch/en-us/cms/blog/2019/05/20/linux-distros-without-systemd/)


### laptops linux
- [Buy a Linux Laptop – Mason Bee](https://masonbee.nz/buy-a-linux-laptop/)
- [A curated list of linux laptop and desktop vendors](https://linuxpreloaded.com/) 

### appimage
- [Releases · TheAssassin/AppImageLauncher](https://github.com/TheAssassin/AppImageLauncher/releases)
- [Releases · AppImage/AppImageUpdate](https://github.com/AppImage/AppImageUpdate/releases)

-[crimeflare/cloudflare-tor: A collaboration to deal with The Great Cloudwall (aka Cloudflare) - NotABug.org: Free code hosting](https://notabug.org/crimeflare/cloudflare-tor)

- [7 Reasons Why Firefox Is My Favorite Web Browser - YouTube](https://www.youtube.com/watch?v=bGTBH9yr8uw)

with: 
- [GitHub - intika/Librefox: Librefox: Firefox with privacy enhancements](https://github.com/intika/Librefox)
- [Web Browsers | privacytools.io](https://www.privacytools.io/browsers/)
- [GitHub - cowlicks/privacypossum: Privacy Possum makes tracking you less profitable](https://github.com/cowlicks/privacypossum)

```
GET  THE WEATHER
curl wttr.in
curl wttr.in/Berlin

GET YOUR IP ADDRESS
curl ifconfig.co

GET YOUR LOCATION
curl ifconfig.co/country
curl ifconfig.co/city
GETNEWS.TECH
curl getnews.tech
curl getnews.tech/trump
curl getnews.tech/nba+finals

CHEAT SHEETS
curl cheat.sh/btrfs

CRYPTOCURRENCY EXCHANGE RATES
curl rate.sx

DICTIONARY
curl 'dict://dict.org/d:operating system'

FUN WITH PARROTS
curl parrot.live
(also checkout parrotsay: https://github.com/matheuss/parrotsay )

FUN WITH RICK ASTLEY
https://github.com/keroserene/rickrollrc
```

Monitor HP 27FW (27'' - Full HD - LED IPS)
Vendido por Worten
-1+€175,99

MONITOR ASUS VZ279HE-W (27'')
Vendido por Worten
-1+€209,99

Monitor ASUS VZ249HE (24'' - Full HD - LED IPS)
Vendido por Worten
-1+€142,99

Monitor HP 24FW (24'' - Full HD - LED IPS)
Vendido por Worten
-1+€127,99


- [Frequently Asked Questions (FAQ) - TFTCentral](https://www.tftcentral.co.uk/faq.htm)
- [DPI Calculator / PPI Calculator](https://www.sven.de/dpi/)
- [VZ279HE-W | Monitores | ASUS Portugal](https://www.asus.com/pt/Monitors/VZ279HE-W/specifications/)
- [Monitor HP 27fw com Áudio Integrado | HP® Portugal](https://www8.hp.com/pt/pt/monitors/product-details/24896270)


[VZ279HE-W Garantia | Monitores | ASUS Portugal](https://www.asus.com/pt/Monitors/VZ279HE-W/HelpDesk_Warranty/)

Parabéns, a sua compra foi efetuada com sucesso
Irá receber um e-mail com informações detalhadas e um link para acompanhar o status da sua compra. Receberá igualmente um SMS com a referência multibanco para o pagamento.

Nº de pedido: 31197475

INFORMAÇÕES DE PAGAMENTO
Entidade: 11589
Referência: 195044320
Montante: 209.99€