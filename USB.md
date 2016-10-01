# USB

`sudo mkdir -p /mnt/usb`

`sudo ls /dev/sd*`

`sudo mount -t vfat /dev/sda1 /mnt/usb`

# PyUSB

see [https://github.com/walac/pyusb](https://github.com/walac/pyusb)

`sudo apt-get install python libusb-1.0-0`

download [pyusb-1.0.0](https://sourceforge.net/projects/pyusb/)

`sudo python setup.py install`

`sudo apt-get install python-usb python3-usb`
