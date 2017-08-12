# Installing on Raspberry Pi / vYacht / Outernet (skylark) system

## Setup Raspberry Pi

* Add empty `ssh` file to boot partition to allow ssh connections
* Edit `/etc/network/interfaces` to connect to vYachtWifi

```bash
auto lo

iface lo inet loopback
iface eth0 inet dhcp

allow-hotplug wlan0
auto wlan0

iface wlan0 inet dhcp
        wpa-ssid "vYachtWifi"
        wpa-psk "vYachtWifi"
```

Connect to Raspberry Pi via ssh and update

```bash
sudo apt-get update && sudo apt-get upgrade -y
```

## Installing Node

```bash
cd
wget https://nodejs.org/dist/v4.3.2/node-v4.3.2-linux-armv6l.tar.gz 
tar -xvf node-v4.3.2-linux-armv6l.tar.gz 
cd node-v4.3.2-linux-armv6l
sudo cp -R * /usr/local/
```

## Installing Earth

```bash
cd
git clone https://github.com/cambecc/earth
cd earth
npm install
node dev-server.js 8080

crontab -e
```

append to crontab
`@reboot /bin/bash -l -c 'cd /home/pi/earth && node dev-server.js 8080'`


## Collecting Outernet Data

```bash
ssh-keygen 
ssh-copy-id outernet@skylark.lan
ssh outernet@skylark.lan

crontab -e
```

append to crontab
`30 * * * * /bin/bash -l -c 'scp -r outernet@skylark.lan:/home/guest/downloads/Weather/data/weather/* /home/pi/earth/public/data/weather/'`


## Setting up rtl-ais

```bash
sudo apt-get install rtl-sdr git librtlsdr-dev libusb-1.0-0-dev -y
cd && git clone https://github.com/dgiardini/rtl-ais
cd rtl-ais
make
```

Test `sudo ./rtl_ais -n`

## Install Computer Core

Follow instructions in the projects [README](https://github.com/ShipsComputer/ComputerCore)