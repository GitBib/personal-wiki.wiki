## Updating Ubuntu

* `sudo apt update`
* `sudo apt upgrade`
* `sudo apt dist-upgrade`
* `sudo apt-get autoremove`
* `sudo apt install update-manager-core`
* `sudo do-release-upgrade`

### Can't upgrade due to low disk space on /boot
* `dpkg -l 'linux-*' | sed '/^ii/!d;/'"$(uname -r | sed "s/\(.*\)-\([^0-9]\+\)/\1/")"'/d;s/^[^ ]* [^ ]* \([^ ]*\).*/\1/;/[0-9]/!d'`
* `sudo apt-get -y purge some-kernel-package`

## Quick installation of rtorrent on seedbox
`https://github.com/arakasi72/rtinst`

## Required Packages
Mediainfo , audacity, Znb, filezilla, makeMKV, mkvtoolnix, 7zip
* `sudo apt-get update`
* `sudo apt-get install firefox`
* `sudo apt-get install mediainfo-gui`
* `sudo apt-get install audacity`

### install usernet
* `sudo apt-get install software-properties-common`
* `sudo add-apt-repository multiverse`
* `sudo add-apt-repository universe`
* `sudo add-apt-repository ppa:jcfp/nobetas`
* `sudo add-apt-repository ppa:jcfp/sab-addons`
* `sudo apt-get update && sudo apt-get dist-upgrade`
* `sudo apt-get install sabnzbdplus python-sabyenc`
* `sudo apt-get install par2-tbb`
* `sudo apt-get install p7zip p7zip-rar`

## Installation of rdp
### Step 1- Install xRDP
* `sudo apt-get update`
* `sudo apt-get install xrdp `
### Step 2- Install preferred desktop environment
**XFCE**
* `sudo apt-get install xfce4`
* `#Optional stuff`
* `sudo apt-get install xfce4-terminal`
* `sudo apt-get install gnome-icon-theme-full tango-icon-theme`


or


**MATE**
* `sudo apt-get install mate-core mate-desktop-environment mate-notification-daemon`
### Step 3- Tell xRDP to use your environment
**XFCE**
`sudo sed -i.bak '/fi/a #xrdp multiple users configuration \n xfce-session \n' /etc/xrdp/startwm.sh`



or


**MATE**


`sudo sed -i.bak '/fi/a #xrdp multiple users configuration \n mate-session \n' /etc/xrdp/startwm.sh`
### Step 4- Firewall permission
* `# allow just RDP through the local firewall`
* `sudo ufw allow 3389/tcp`
* `# restart xrdp `
* `sudo /etc/init.d/xrdp restart`


### Xrdp creates a strange directory called thinclient_drives
> In Ubuntu 18.04, Bionic Beaver, if you are using xrdp for remote access, you may notice a directory called "thinclient_drives" appearing in your home directory. In the permissions it may show a bunch of question marks, which looks scary.


`sudo umount $HOME/thinclient_drives`

