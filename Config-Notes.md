OS: https://github.com/davesteele/comitup



## Adding Gui and xrdp

(from this guide: https://linuxize.com/post/how-to-install-xrdp-on-raspberry-pi/ )

`sudo apt-get install raspberrypi-ui-mods xinit xserver-xorg`

`sudo reboot`

`sudo apt install xrdp `

`sudo adduser xrdp ssl-cert  `

## Setup I2C on your Raspberry Pi

https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c


`sudo apt-get install -y python-smbus`
`sudo apt-get install -y i2c-tools`

`sudo raspi-config `

and follow the prompts to install i2c support for the ARM core and linux kernel

## Install Python and Pip

`sudo apt install python3 idle3`

`sudo apt install python3-pip`



## Install the Adafruit stepper motor HAT library.

NOT WORKING 

`sudo pip install git+https://github.com/adafruit/Adafruit-Motor-HAT-Python-Library `

Alternative: https://github.com/adafruit/Adafruit_CircuitPython_MotorKit


## Install OpenCV


Open CV: https://www.pyimagesearch.com/2018/09/19/pip-install-opencv/

`pip3 install --upgrade pip`

`pip3 install opencv-python`

sudo apt-get install libatlas3-base


## Pinouts

Pin 12 = Firing Relay

Pin 13 = X Axis Limit 

Pin 14 = Y Axis Limit 

Pin 21 = LED Data Pin