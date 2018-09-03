# hacking  
página dedicada às distros de [hacking, pentesting, forensics etc |DistroWatch.com](https://distrowatch.com/search.php?ostype=All&category=Forensics&origin=All&basedon=All&notbasedon=None&desktop=All&architecture=All&package=All&rolling=All&isosize=All&netinstall=All&language=All&defaultinit=All&status=Active#simple)

- [Kali Linux | Penetration Testing and Ethical Hacking Linux Distribution](https://www.kali.org/)
- [Parrot Project - The best choice for security experts, developers and crypto-addicted people.](https://www.parrotsec.org/)
- [BlackArch Linux - Penetration Testing Distribution](https://www.blackarch.org/)

![BlackArch Linux](https://www.blackarch.org/images/screenshots/fluxbox.png "BlackArch Linux")



### links
* [Top 50 InfoSec Blogs You Should Be Reading | Digital Guardian](https://digitalguardian.com/blog/top-50-infosec-blogs-you-should-be-reading)
* [LionSec/katoolin: Automatically install all Kali linux tools](https://github.com/LionSec/katoolin)
* [HackerSploit - YouTube](https://www.youtube.com/channel/UC0ZTPkdxlAKf-V33tqXwi3Q)
* [How to Monitor a Network in Real-Time - Shodan Help Center](https://help.shodan.io/guides/how-to-monitor-network)
* [Screetsec/LALIN: this script automatically install any package for pentest with uptodate tools , and lazy command for run the tools like lazynmap , install another and update to new #actually for lazy people hahaha #and Lalin is remake the lazykali with fixed bugs , added new features and uptodate tools . It's compatible with the latest release of Kali (Rolling)](https://github.com/Screetsec/LALIN)
* [SSTec Tutorials - YouTube](https://www.youtube.com/channel/UCHvUTfxL_9bNQgqzekPWHtg)
* [Search the Web Privately with Your Own Locally Hosted Searx Instance - YouTube](https://www.youtube.com/watch?v=fKOorVJzQas&list=PL4zzNO1AFRUl8HhXpDFH8u-lIiqaBKuGT)
* [Null Byte - YouTube](https://www.youtube.com/channel/UCgTNupxATBfWmfehv21ym-g)
* [SSTec Tutorials - YouTube](https://www.youtube.com/channel/UCHvUTfxL_9bNQgqzekPWHtg)
* [Penetration Testing Tools - Kali Linux](https://tools.kali.org/)
* 













### dicas
- [Parrot Project - faq](https://docs.parrotsec.org/FAQ)

>What should my sources.list look like?

>/etc/apt/sources.list should be EMPTY
```
/etc/apt/sources.list.d/parrot.list should contain the following content

deb http://deb.parrotsec.org/parrot stable main contrib non-free
#deb-src http://deb.parrotsec.org/parrot stable main contrib non-free
```

- [Top 9 Things to Do After Installing Kali Linux « Null Byte :: WonderHowTo](https://null-byte.wonderhowto.com/how-to/top-9-things-do-after-installing-kali-linux-0186450/)

`apt-get install git`

>.bash_aliases
```
alias ls='ls --color=always -rthla'

function apt-updater {
	apt-get update &&
	apt-get dist-upgrade -Vy &&
	apt-get autoremove -y &&
	apt-get autoclean &&
	apt-get clean &&
	reboot
	}
```

>terminal multiplexer

`apt install tmux screen tilix`
>[Tilix: A tiling terminal emulator](https://gnunn1.github.io/tilix-web/)

>Install Your Favorite Hacking Tools

    Aircrack-ng: Wireless WEP/WPA cracking utilities.
    BeEF: Browser exploitation framework via web applications.
    Burp Suite: Graphical application designed for web application security.
    Hydra: Login password brute-forcing utility.
    Nikto: Web server security scanner.
    Maltego: Open-source forensics and intelligence gathering.
    Nmap: Port scanner and network mapper.
    Wireshark: Graphical application for network traffic analysis.

`apt-get install maltego metasploit-framework burpsuite wireshark aircrack-ng hydra nmap beef-xss nikto`

>
