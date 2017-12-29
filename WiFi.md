### WiFi

[PiHut](https://thepihut.com/blogs/raspberry-pi-tutorials/16018016-how-to-setup-wifi-on-the-raspberry-pi-raspbian)

`sudo cp /etc/wpa_supplicant/wpa_supplicant.conf /etc/wpa_supplicant/wpa_supplicant.conf.bak`

`sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`

	ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
	update_config=1
	
	network={
	        ssid="SSID"
	        psk="PASSWORD"
	}

`sudo ifconfig`

	...
	wlan0     Link encap:Ethernet  HWaddr 00:0f:60:0c:46:30
	          inet addr:192.168.1.106  Bcast:192.168.1.255  Mask:255.255.255.0
	...

### Hotspot
[Hotspot](http://elinux.org/RPI-Wireless-Hotspot)

### Panda PAU03 

[Manual](http://www.pandawireless.com/download/PWUsersManual4Linux_v1.0s.pdf)

[Driver](http://www.pandawireless.com/Drivers%20|%20Panda%20Wireless.html)

### Source
NB! not yet

(https://elinux.org/RPi_Kernel_Compilation#Get_the_kernel_source)

Download [rpi-4.9.y](https://github.com/raspberrypi/linux/archive/rpi-4.9.y.tar.gz)

Move in `/usr/src`

`sudo mv linux-rpi-4.9.y.tar.gz /usr/src`

Extract

`cd /usr/src/`

`sudo tar -xzfv linux-rpi-4.9.y.tar.gz`

`sudo mv linux-rpi-4.9.y 4.9.y`

create the link

`sudo rm /lib/modules/4.9.35+/build`

`sudo rm /lib/modules/4.9.35+/src`

`sudo ln -s /usr/src/4.9.y /lib/modules/4.9.35+/build`

`sudo ln -s /usr/src/4.9.y /lib/modules/4.9.35+/src`

include the current kernel config

`sudo modprobe configs`

`sudo cp /proc/config.gz /usr/src/4.9.y/`

`cd /usr/src/4.9.y`

`sudo gunzip config.gz`

`sudo mv config .config`

sudo apt-get install bc

sudo make prepare
