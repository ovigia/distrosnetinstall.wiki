# openbox
[OPENBOX - MINIMAL DEBIAN 9 - YouTube](https://www.youtube.com/watch?v=J5UW0gSv2Nc)

### Lista de comandos: **** PARA CONFIGURAR WIFI COM WPA ****

Com o cabo conectado inicie sua maquina. Teste a conexão e faça a instalação do pacote:  
`apt install isc-dhcp-client`

wpa_passphrase [ssid] [password] 

colocar a saida para o arquivo: /root/wpa.conf 

wpa_supplicant -Dwext -i[interfaceWifi] -c/root/wpa.conf 

`dhclient [interfaceWifi]`

Como root: 

`apt install openbox obconf obmenu lxterminal leafpad apt install pcmanfm tint2 nitrogen xinit

Criar arquivo /home/usuario/.xinitrc 

```
#!/bin/bash  
exec openbox-session
```

### Iniciar o openbox

`startx`

#### Aparencia 

`apt install lxappearance gnome-backgrounds compton`

### Criar arquivo /home/usuario/.config/openbox/autostart.sh

```
nitrogen --restore &
tint2 &
compton &
```
### Para audio:

`apt install pulseaudio pavucontrol`

### Para controle do wifi:

`apt install wicd*`

### Arquivos de conf do Openbox

**Atalhos e mais algumas coisinhas...**
>/home/usuario/.config/openbox/rc.xml  

**Controle do Menu do OpenBox**
>/home/usuario/.config/openbox/menu.xml 





