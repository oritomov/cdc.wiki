# Boot

`sudo nano /etc/rc.local `

	...
	#update-rc.d mpd disable
	service mpd stop
	cd /home/pi
	python /home/pi/cdc.py&
