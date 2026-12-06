# rainbox
This is the groovebox built using Sunvox for Raspberry Pi 4.

**About**

I created my own version of this build as there is no adequate documentation available online for the equipment I had available when I built this. It was all outdated or applied to different models. There is some work taken from other places, and I'll cite those as we go along.

You will have a box which functions like this/

You can plug in an audio interface and have a modular effects bay similar to the Poly Beebo guitar pedals.

Watch guides on Sunvox for a better idea of using the environment. 



**Ingredients**

1x Raspberry Pi 4 - 2gb RAM model
1x Arduino UNO
1x 7" touch screen HDMI
3x rotary encoders (this build uses KY040 encoders)
1x Waveshare i2c audio hat

HDMI to mini HDMI cable or adapter
Dupont cables - Female to male
Copper heat sinks (cooler optional)

also

MIDI keyboard with USB
Computer to code and flash software

Power source (type-C) for unit (I use a power bank)



**How to**

1:  Download RealTimePi from it’s official site: https://unofficialpi.org/Distros/RealtimePi/

2: Use Etcher or Raspberry Pi Imager once extracted to etch the file onto the SD card you will be using.

Download cdmline.txt and config.txt and copy them to the root folder of your SD card, overwriting the old files.

Put the SD card into your Raspberry Pi and begin boot. 


3: Log into your Pi using secure shell. Open a terminal window and type:

ssh pi@realtimepi
password is “raspberry”

Once inside, type and enter: 
sudo raspi-config

Set boot settings to automatic boot on console login.

Exit and enter
sudo apt-mark hold raspberrypi-kernel

4:  

sudo apt-get update
sudo apt-get install libsdl2-2.0-0 qjackctl xorg awesome

When prompted for real time process priority, press yes.

sudo apt-get clean

4b optional: Create a folder called bin

Cd /
mkdir bin
cd bin

5: 
wget [sunvox new link]
unzip -p sunvox-2.0e.zip sunvox/sunvox/linux_arm_armhf_raspberry_pi/sunvox_lofi  [greater than] /home/pi/bin/sunvox_lofi
chmod +x /home/pi/bin/sunvox_lofi /home/pi/bin/sunvox.sh

6:
d ~/
sudo apt-get install gawk bison
wget -4c https://ftp.gnu.org/gnu/glibc/glibc-2...
tar -zxvf glibc-2.29.tar.gz
mkdir glibc229
cd glibc229
../glibc-2.29/configure --prefix=/opt/glibc
make
make install
export LD_LIBRARY_PATH=/opt/glibc/lib


 7: Reboot the Raspberry Pi, you will now be able to run SunVox.

 Touch screen LCD preferred for controls, though a mouse can be plugged in. Common issue: no touch due to data only USB cable - check your USB lead is the correct type for transmitting this data before troubleshooting in other ways.
