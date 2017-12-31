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

`sudo nano /etc/network/interfaces`

place

	auto wlan0

just above

	iface wlan0 inet static

`sudo nano /etc/rc.local`

	iptables-restore -c < /etc/iptables.ipv4.nat