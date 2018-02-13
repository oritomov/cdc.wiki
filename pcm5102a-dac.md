see [HiFiBerry Configuring Linux 4.x or higher](https://support.hifiberry.com/hc/en-us/articles/205377651-Configuring-Linux-4-x-or-higher)

![](http://pi4j.com/images/p5header.png)

P5 Header pinout

| Pin Number 	| Pin Name Rev2 | Hardware Notes 	| Alt 0 Function 	| Other Alternative Functions |
|---------------|---------------|-----------------------|-----------------------|-----------------------------|
| P5-01 	| 5V0 		| Supply through input poly fuse | 	| 	|
| P5-02 	| 3.3 V 	| 50 mA max (combined with P1) | 	| 	|
| P5-03 	| GPIO28 	| 	| I2C0_SDA 	| _**ALT2 = PCM_CLK**_ 	|
| P5-04 	| GPIO29 	| 	| I2C0_SCL 	| _**ALT2 = PCM_FS**_ 	|
| P5-05 	| GPIO30 	| 	| 	| ALT2 = PCM_DIN <br> ALT3 = UART0_CTS <br> ALT5 = UART1_CTS |
| P5-06 	| GPIO31 	| 	| 	| _**ALT2 = PCM_DOUT**_ <br> ALT3 = UART0_RTS <br> ALT5 = UART1_RTS |
| P5-07 	| GND 		| 	| 	| 	|
| P5-08 	| GND 		| 	| 	| 	|

### Install HiFiBerry

`sudo nano /boot/config.txt`

	#dtparam=audio=on

	dtoverlay=hifiberry-dac

`sudo nano /etc/modules`

	#snd_bcm2835	# comment out this line to disable onboard audio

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
