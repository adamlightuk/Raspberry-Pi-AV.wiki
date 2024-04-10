Next we can start some more advanced setups for controlling the Pi remotely and setting up some functions for the Pi to operate. Some of these processes should be installed as the only system on the Pi. Many of them use web servers which can interfere with each other if on the same device.

# 2.1: Remote Access

Accessing the Pi over the network means you don't have to connect a keyboard, mouse, monitor to make changes. There are a few useful methods below.

## SSH

This will provide you with a remote command line.

To enable, in a terminal enter the following commands:

`sudo systemctl enable ssh`

`sudo systemctl start ssh`

Then you can access SSH in an SSH client like [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)

In Putty with SSH selected and port 22, enter the Raspberry Pi’s IP address and click **open**. After entering the Pi’s password, you should have access to its command line. _(The Pi’s default username is ‘Pi’)_

## VNC

This will provide a full desktop experience over the network.

Install using `sudo apt install realvnc-vnc-server realvnc-vnc-viewer`

Then `sudo raspi-config`

Select **Interfacing Options**, select **VNC** and then **Yes**.

Access the remote desktop using [RealVNC VNC Viewer](https://www.realvnc.com/en/connect/download/viewer/) and, like PuTTY, enter the Pi’s IP address, user and password.

## SFTP

SSH also supports file transfer. Using [FileZilla](https://filezilla-project.org/), you can send and download files to and from the Pi over the network. Start a new connection in the same way with IP address, user and password. You are then presented with your file system on the left and the Pi’s file system on the right. You can then drag and drop or copy and paste files around easily.

# 2.2: NDI Monitor - Dicaffeine (Live stream IP Video to the Pi)

[Dicaffeine](https://dicaffeine.com/) is an NDI player that takes an NDI source and outputs it to HDMI. To achieve quality results: the Pi should be on a wired Ethernet LAN connection; only Raspberry Pi 4 is capable of smooth playback; Dicaffeine is the only program on a clean OS.

To install, run the following commands in a terminal:

`wget -O - http://dicaffeine.com/repository/dicaffeine.key | sudo apt-key add -`

`echo "deb https://dicaffeine.com/repository/ buster main non-free" | sudo tee -a /etc/apt/sources.list.d/dicaffeine.list`

`sudo apt update`

`sudo apt install -y dicaffeine`

You should now be able to open the Raspberry Pi’s IP address in a browser on the network and control playback of NDI. The password is **admin**

From this page, you can select NDI sources and play them full screen on the Pi’s HDMI. If the Pi struggles to playback smoothly, you can also select a lower resolution playback to minimise dropped frames.

The developer claims that 720p30 is handled smoothly on a raspberry pi 4, while 1080p30 will have a few dropped frames.

_You could send NDI from OBS, NDI cameras, NDI Tools, Adobe Applications etc._