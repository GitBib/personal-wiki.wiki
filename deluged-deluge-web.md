* `apt-get install deluged deluge-web deluge-console deluge-common`
* `adduser torrents`
* `mkdir /home/torrents/downloads`


**/etc/systemd/system/deluged.service:**
> [Unit]


> Description=Deluge Bittorrent Client Daemon


> Documentation=man:deluged


> After=network-online.target



> [Service]


> Type=simple


> User=torrents


> Group=torrents


> UMask=000


> ExecStart=/usr/bin/deluged -d


> Restart=on-failure


> TimeoutStopSec=300



> [Install]


> WantedBy=multi-user.target



**/etc/systemd/system/deluge-web.service:**
> [Unit]


> Description=Deluge Bittorrent Client Web Interface


> Documentation=man:deluge-web


> After=network-online.target deluged.service


> Wants=deluged.service


> [Service]


> Type=simple


> User=torrents


> Group=torrents


> UMask=022


> ExecStart=/usr/bin/deluge-web


> Restart=on-failure


> [Install]


> WantedBy=multi-user.target


**/home/torrents/.config/deluge/web.conf**
> "default_daemon": "",


**on**


> "default_daemon": "127.0.0.1:58846",


`iptables -I INPUT -p tcp --dport 8112 ! -s 127.0.0.1 -j REJECT`