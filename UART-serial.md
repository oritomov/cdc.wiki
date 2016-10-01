# UART serial

`sudo apt-get install python-serial`

`sudo nano /boot/cmdline.txt `

remove below: 

`console=serial0,115200 console=tty1`

`sudo nano /etc/inittab `

remove below: 

`T0:23:respawn:/sbin/getty -L ttyAMA0 115200 vt100`
