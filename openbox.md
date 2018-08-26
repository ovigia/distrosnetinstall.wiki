# openbox


Lista de comandos: **** PARA CONFIGURAR WIFI COM WPA ****

Com o cabo conectado inicie sua maquina. Teste a conexão e faça a instalação do pacote:  
`apt install isc-dhcp-client`

wpa_passphrase [ssid] [password] 

colocar a saida para o arquivo: /root/wpa.conf 

wpa_supplicant -Dwext -i[interfaceWifi] -c/root/wpa.conf 

`dhclient [interfaceWifi]`