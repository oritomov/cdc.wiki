see [HiFiBerry Configuring Linux 4.x or higher](https://support.hifiberry.com/hc/en-us/articles/205377651-Configuring-Linux-4-x-or-higher)

![](https://camo.githubusercontent.com/6ba7d881f6d29e904515129e1f432817c0aa87b8/687474703a2f2f692e696d6775722e636f6d2f664d38315a67492e6a7067)

`sudo nano /boot/config.txt`

	#dtparam=audio=on
	#dtparam=i2c_arm=on
	#dtparam=i2s=on
	dtoverlay=hifiberry-dac

`sudo nano /etc/modules`

	#snd_bcm2835
	snd_soc_bcm2708
	snd_soc_bcm2708_i2s
	bcm2708_dmaengine
	snd_soc_pcm5102a
	snd_soc_hifiberry_dac

`sudo nano /etc/asound.conf`

	pcm.!default  {
	 type hw card 0
	}
	ctl.!default {
	 type hw card 0
	}

`aplay -l`

	**** List of PLAYBACK Hardware Devices ****
	card 0: sndrpihifiberry [snd_rpi_hifiberry_dac], device 0: HifiBerry DAC HiFi pcm5102a-hifi-0 []
	  Subdevices: 1/1
	  Subdevice #0: subdevice #0
