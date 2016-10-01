# Boot

`sudo nano /etc/rc.local `

	...
	update-rc.d mpd disable
	python /home/pi/cdc.py&
