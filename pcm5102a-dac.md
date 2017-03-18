see [HiFiBerry Configuring Linux 4.x or higher](https://support.hifiberry.com/hc/en-us/articles/205377651-Configuring-Linux-4-x-or-higher)

![](https://camo.githubusercontent.com/6ba7d881f6d29e904515129e1f432817c0aa87b8/687474703a2f2f692e696d6775722e636f6d2f664d38315a67492e6a7067)

P5 Header pinout, top row

As seen from the back of the board:

| Pin Number 	| Pin Name Rev2 | Hardware Notes 	| Alt 0 Function 	| Other Alternative Functions |
|---------------|---------------|-----------------------|-----------------------|-----------------------------|
|P5-01 	| 5V0 	| Supply through input poly fuse | | | |
|P5-03 	| GPIO28 |		| I2C0_SDA 	| ALT2 = PCM_CLK |
|P5-05 	| GPIO30 |		|	| ALT2 = PCM_DIN  ALT3 = UART0_CTS ALT5 = UART1_CTS |
|P5-07 	| GND | | | | |

P5 Header pinout, bottom row

As seen from the back of the board:

| Pin Number 	| Pin Name Rev2 | Hardware Notes 	| Alt 0 Function 	| Other Alternative Functions |
|---------------|---------------|-----------------------|-----------------------|-----------------------------|
| P5-02 	| 3.3 V 	| 50 mA max (combined with P1) | | |
| P5-04 	| GPIO29 	|	| I2C0_SCL 	| ALT2 = PCM_FS |
| P5-06 	| GPIO31 	|	|	| ALT2 = PCM_DOUT ALT3 = UART0_RTS ALT5 = UART1_RTS |
| P5-08 	| GND | | | |

![](http://wiringpi.com/wp-content/uploads/2013/03/gpio21.png)

![](http://pi4j.com/images/p5header.png)

### Install HiFiBerry

`sudo nano /boot/config.txt`

	#dtparam=audio=on

	dtoverlay=hifiberry-dac

`sudo nano /etc/modules`

	#snd_bcm2835	# comment out this line to disable onboard audio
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
