# Raspberry Pi

A Raspberry Pi is suitable for running Tronbit, as long as it has sufficient RAM. 
Check which device you have on the [Raspberry Pi product series page](https://www.raspberrypi.com/news/raspberry-pi-product-series-explained/) and ensure you have > 512MB of memory, such as 1gb. 
512 gb may be suitable with some additional configuration. 
A 64 bit OS is highly recommended.

## Deploying Tronbyt Manager to a Raspberry Pi

### Basic setup

If you are starting fresh, use the [Raspberry Pi imager](https://www.raspberrypi.com/software/) to install the Raspberry Pi OS 964-bit) onto an SD card.
Be sure to apply [OS customization settings](https://www.raspberrypi.com/documentation/computers/getting-started.html#advanced-options) to allow your Pi to connect to WiFi, and note the hostname, username and password set.

After putting the SD card into the Pi and booting it, you can connect to the Pi remotely via SSH. 
In Windows 10/11, MacOS and Linux, this functionality is built in. 
Otherwise, [you will need to install 3rd party software like PuTTY](https://www.howtogeek.com/311287/how-to-connect-to-an-ssh-server-from-windows-macos-or-linux/#use-a-third-party-utility-to-ssh-on-windows). 
[Open a command prompt](https://www.howtogeek.com/235101/10-ways-to-open-the-command-prompt-in-windows-10/) and type:
``` ssh username@hostname ``` followed by the password, where ```username``` ```hostname``` and the password are all the items you configured during the pi setup. 

### Installing prerequisites

On your Pi, type or copy/paste the following commands:
```
sudo apt update
sudo apt upgrade -y
```
This will check for and install updates for existing packages

```
curl -sSL https://get.docker.com | sh
```
This will install Docker using the official Docker script

Replace ```your_username``` with the username being used on the Pi before running:
```
sudo usermod -aG docker your_username
```
This will allow you to run Docker commands without re-entering your password every time. 
This is an optional but reccomended step.
If you run it, log out (type ```exit```) and log back in.

Test the install by running
```
docker run hello-world
```

If you see a message indicating Docker is up and running, you can follow the instructions on the [Server readme](https://github.com/tronbyt/server?tab=readme-ov-file#installation)





# Tronbyt Devices

You can obtain a [TronByt device](https://pixohardware.store/product/tronbyt-dev-kit/) in order to display images from the Tronbyt server.

### Using the WiFi config portal
The firmware has a rudimentary wifi config portal page that can be accessed by joining the TRONBYT-CONFIG network and navigating to http://10.10.0.1
 
[WiFi Config Portal How-To Video](https://www.youtube.com/watch?v=OAWUCG-HRDs)