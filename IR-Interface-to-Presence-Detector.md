https://learn.adafruit.com/using-an-ir-remote-with-a-raspberry-pi-media-center/configure-and-test <br>
>     sudo modprobe lirc_rpi    
>     sudo kill $(pidof lircd)
>     mode2 -d /dev/lirc0

If mode2 isn't present: 
>    sudo apt-get install lirc

Record buttons using this command
>     irrecord -d /dev/lirc0 <config_file_name>.conf

Before you do this, you will want to identify your button names if you are using a remote.
>     irrecord --list-namespace|grep -i <partial name of desired button>

This should generate a config file that you can use to talk to receive commands from your remote or send commands from your pi to a device.

After this, you should be able to start the service:
sudo service lirc start


Put the config file here:
 /etc/lirc/lircd.conf


Edit this file> the part below is the most significant:
/etc/lirc/hardware.conf

LIRCD_ARGS="--uinput"


>    # Run "lircd --driver=help" for a list of supported drivers.
>    DRIVER="default"
>    # usually /dev/lirc0 is the correct setting for systems using udev
>    DEVICE="/dev/lirc0"
>    MODULES="lirc_rpi"

infrared emission sensor module ky-005 circuit


Look at the latter half of this video:
https://www.youtube.com/watch?v=vOTL_zXQ7Z4

This is from a tutorial. http://www.instructables.com/id/Raspberry-Pi-Universal-Remote/?ALLSTEPS
Change /etc/modules to add these lines:
lirc_rpi gpio_in_pin=23 gpio_out_pin=22


This is really close to what we want. It is just wired for the wrong IR emitter. <br>
http://mvartan.com/2014/11/25/controlling-your-tv-or-any-ir-device-with-raspberry-pi/
