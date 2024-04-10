# 1.0: Intro

The Raspberry Pi is a fairly powerful computer box capable of many useful things in the live event/broadcasting field. I’ve collated my experimentation and ideas into this document so that you can use your Raspberry Pi at live events/streams. For most of this guide, I will use configuration through the terminal. This means the steps should work on both a headless and desktop OS.

The Raspberry Pi is a barebones single board computer (SBC). When you buy a Pi, there are several things you'll need to get started. 

You should probably mount your Pi in a case. These allow you to mount it somewhere (e.g. in a rack or under a desk) and also ensures that components aren't shorted out and cause damage. It is recommended for Pi 4s and later to use a [fan ](https://www.raspberrypi.com/products/raspberry-pi-4-case-fan/)which most cases have a place to mount inside. This is due to the higher power in these newer Pis creating more heat. 

Unlike a PC or Laptop, the Pi doesn't have a screen, a power supply, a power button or any onboard storage. You'll need a Micro SD card to write the OS to.
Raspberry Pi has a [guide](https://www.raspberrypi.com/documentation/computers/getting-started.html) for all of this too.
Raspberry Pi Configuration

Tools Required:
* Raspberry Pi (any model)
* SD or Micro SD Card
* SD Card Reader
* [Raspberry Pi Imager Software](https://www.raspberrypi.org/downloads/) for Windows, Mac and Linux
* Power Cable
* Keyboard
* Mouse
* Display

# 1.1: Install the OS

Ensure the SD card is empty; the contents will be deleted in the process.

Load the Raspberry Pi OS onto the SD using the Raspberry Pi Imager Software. If you are installing a custom software image like Playoutbee, you can also select that here.

![Raspberry Pi Imager](https://files.gitbook.com/v0/b/gitbook-legacy-files/o/assets%2Fraspberry-pi-broadcast-configuration%2F-MXYUkzUcpAv3cYhAaCm%2F-MXYXtJvIKdldAJqaDCU%2F0.png?generation=1617651539789832&alt=media)

Select the OS and SD card and click 'Write'

The writing process could take a while.

# 1.2: Initial Setup

Insert the SD card into the Raspberry Pi. Plug in a display, mouse and keyboard. Then plug the Pi into power. Ensure the power supply matches the [requirements](https://www.raspberrypi.org/documentation/hardware/raspberrypi/power/README.md) for your model of Pi. The Pi will then boot.

You will then be greeted with a welcome screen. Click **Next**.

Set the Country and Timezone. Click **Next**.

Enter a new password for the Pi. Write this down. If the Pi is out of view of the public, you could stick a label with the password on it. Click **Next**.

The Pi will ask about display resolution. We’ll configure this manually later. Click **Next**.

The Pi will ask about a wireless network. We’ll configure this manually later. Click **Skip**.

The Pi will try and update its software, as we haven't configured a network yet, we can do this later. Click **Skip**.

Setup Complete. Click **Done**.

Press **CTRL + ALT + T** to open a terminal.

Type : `sudo raspi-config`

Select **Network Options**, then **N1 Hostname**.

Change the Hostname to something recognisable. Pay attention to which characters are allowed.

Select **OK** and **Finish**. Reboot the Pi by selecting **Yes** when prompted.

# 1.3: Configure Network Settings

To be able to communicate with the Pi over the network, it needs a static IP address (or hostname) that we can always access. It’s important to **write down the IP addresses** given to each Pi as well as labelling them so we don’t assign multiple devices to the same address accidentally and can pinpoint which device is associated with each network address. _Your IP address needs to be [within your network](https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/13788-3.html). It is a good idea to change the range of DHCP (automatic IP addressing) to exclude the static IP addresses using your router config._

We’ll set this up using a terminal window. To open one press **CTRL + ALT + T** .

## Using WiFi

Type:

`ifconfig`

To check what the wireless interface is called. It should be `wlan0`.

Type: `sudo iwlist wlan0 scan`

Find the desired network and its ESSDI tag.

Type: `sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`

This will open the WiFi config in a text editor called Nano.

Add the following lines: (Quote marks are vital)

`network={`

 `ssid=”[network ESSDI]”`

 `psk=”[network password]”`

Press **Ctrl-X** then **Y** then **ENTER** to save and exit.

Type: `sudo nano /etc/dhcpcd.conf`

This will open the network config file in a text editor called Nano.

Add the following lines at the end of the file:

`interface wlan0`

`static ip_address=[IP address]/24`

`static routers=[Router IP address]`

`static domain_name_servers=[Router IP address]`

Press **Ctrl-X** then **Y** then **ENTER** to save and exit. Type `sudo reboot` .

## Using Ethernet

Type: `sudo nano /etc/dhcpcd.conf`

This will open the network config file in a text editor called Nano.

Add the following lines at the end of the file:

`interface eth0`

`static ip_address=[IP address]/24`

`static routers=[Router IP address]`

`static domain_name_servers=[Router IP address]`

Press **Ctrl-X** then **Y** then **ENTER** to save and exit. Type `sudo reboot` .

# 1.4: Configure AV settings for Broadcasts

When using the Raspberry Pi as a video device, we need to be able to control exactly what it’s sending over the HDMI so it can be seen by a vision mixer without compatibility issues. For example, sending 4K to an HD switcher. We’ll change the HDMI output to 1080P 25Hz which is the standard used in my video system. If you use a different standard, you will need to set a different HDMI mode. These are documented [here](https://www.raspberrypi.com/documentation/computers/config_txt.html#hdmi-mode) under hdmi_mode.

In a terminal, enter `sudo nano /boot/config.txt`

Change the following settings:

`disable_overscan=1` (This ensures the image takes up the whole screen)

`hdmi_drive=2` (This enables Audio over HDMI)

`hdmi_group=1` (Sets the type of signal to standard broadcast resolutions)

`hdmi_mode=33` (Specifies resolution and frequency. In this case 1080p25)

Press **Ctrl-X** then **Y** then **ENTER** to save and exit. Type `sudo reboot` .

# 1.5: Initial Setup Conclusion

You're done! That's all the setup needed for the Pi to be usable.

Now would be a good time to run `sudo apt-get update` and `sudo apt-get upgrade`

[Next Page - 2: Further Setup](https://github.com/adamlightuk/Raspberry-Pi-AV/wiki/2%E2%80%90Further-Setup)