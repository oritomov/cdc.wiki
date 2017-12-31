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

`sudo nano /etc/rc.local`

	ifconfig wlan0 192.168.2.1
	service udhcpd restart

### Panda PAU03 

[Manual](http://www.pandawireless.com/download/PWUsersManual4Linux_v1.0s.pdf)

[Driver](http://www.pandawireless.com/Drivers%20|%20Panda%20Wireless.html)

### Source
NB! not yet

`sudo apt-get install bc`

(https://elinux.org/RPi_Kernel_Compilation#Get_the_kernel_source)

Download 

`cd /usr/src/`

`sudo git clone --depth 1 git://github.com/raspberrypi/linux.git /usr/src/linux`

create the link

`sudo rm /lib/modules/4.9.59+/build`

`sudo rm /lib/modules/4.9.59+/src`

`sudo ln -s /usr/src/linux /lib/modules/4.9.59+/build`

`sudo ln -s /usr/src/linux /lib/modules/4.9.59+/src`

include the current kernel config

`sudo modprobe configs`

`sudo cp /proc/config.gz /usr/src/linux`

`cd /usr/src/linux`

`sudo gunzip config.gz`

`sudo mv config .config`

Pre-things

`sudo make prepare`

`sudo make scripts`

`sudo make modules`
