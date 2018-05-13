# youtube-dl
>download videos from youtube.com or other video platforms

## índice
* [links](#links)
* [dicas](#dicas)






#### links
* [rg3/youtube-dl: Command-line program to download videos from YouTube.com and other video sites](https://github.com/rg3/youtube-dl)
* 





#### dicas
* instalar via apt
```
apt install youtube-dl youtube-dl-gui
```
* instalar via pip ou script
>To install it right away for all UNIX users (Linux, OS X, etc.), type:
```
sudo curl -L https://yt-dl.org/downloads/latest/youtube-dl -o /usr/local/bin/youtube-dl
sudo chmod a+rx /usr/local/bin/youtube-dl
```
>If you do not have curl, you can alternatively use a recent wget:
```
sudo wget https://yt-dl.org/downloads/latest/youtube-dl -O /usr/local/bin/youtube-dl
sudo chmod a+rx /usr/local/bin/youtube-dl
```
>You can also use pip:
```
sudo -H pip install --upgrade youtube-dl
```

* download da info do video
```
youtube-dl -F link
```
* download de playlist
```
youtube-dl -f bestaudio[ext=webm] PL11E33A6AEEB2674F

youtube-dl --playlist-start 37 -f 'bestaudio[ext=webm]/best' PL11E33A6AEEB2674F
```






