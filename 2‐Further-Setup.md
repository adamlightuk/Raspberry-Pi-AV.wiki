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