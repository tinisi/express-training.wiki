
## Setting up a VirtualBox Development Environment

The purpose of this is to document the steps needed to get the asthmapolis-server running on an Ubuntu VM running locally in VirtualBox.

The main README.md describes how to get the server running "natively" on Mac OSX, by using homebrew etc to provide neede depdendencies.

Since the test and production servers are running on Ubuntu, a develper might want to try to set up an environment that is one step closer to the production environment by using a locally hosted VM.

The steps described here to set up Ubuntu on VirtualBox are NOT meant to exactly reproduce our AWS hosted test and production servers, to provide the convenenience of working in a VM locally in an environment that is "close enough" to test and prod to not cause any issues not caused by a Mac OSX native install of the server and dependencies.

### Editing Files and git operations

This whole set up is more isolated and reproducible than running on Mac OSX "bare metal" install, but it does introduce some wrinkles in the development process if you are used to editing code locally with a GUI editor.

There may be a better way, such as installing samba on a dev server, or mastering VirtualBox shared folders, but I find that the relatively inexpensive application "ExpandDrive" is a great solution. It lets you mount what appears to be a regular hard drive over sftp and supports many other protocols. It plays nice with Sublime, other than some occasional issues with folder refresh.

However, git is fussy about working over mounted drives. I've never had any luck working over a samba share or any other kind of remote drive with a git client. So, my workflow is to do all git operations with the command line client while logged on to the VirtualBox VM over ssh, but edit files using an ExpandDrive mounted volume in SUblime.

### Assumptions

I am assuming you have used VirtualBox and run through the Ubuntu interactive installer or have some experience installing LINUX on bare metal.

### Overview

We will be making a new bare VM in VirtualBox, mounting the smallest "net install" ISO image provided by Ubuntu and then running through the Ubuntu interactive installer to create a running VM.

The next step is to "manually" install our server wide dependencies such as mongo and redis, and some development tools like git and make.

I will be setting aside an image (a VirtualBOX .VDI) of this to use as a starting point for further installs. This image will have a generic build user (ubuntu) that is a suduer.

After we have that safety net in place, I will install some other server wide development tools that may not be "standard" to Propeller Health. If you want to set this up for yourself, you might want to start with the previous image.

Once those other installs are complete, I will set aside another image as a "known starting point" for future builds. This image will also only have one "generic" user so that it can be shared.

The final set of instructions, in a follow up article, are to install a user for myself and my own preferred development environment and to deploy the asthmapolis-server node app.

### Create a VirtualBox VM and install Ubuntu

The first step is to create a bare VM in VirtualBox.

Start that process by clicking the "New" icon, which for some reason is a gear not a plus sign.

These are the notable settings I used, otherwise just defaults and obvious choices.

**VirtualBox VM settings**

* Linux/Ubuntu
* 4 GB RAM
* Variable size HD (sparse image)
* 40 GB
* Network set to bridged adapter, attached to Airport

As of April 2015, around the time of the 2.7 release, per Ian, these are the versions of Ubuntu we are using:

prod: 12.04  
dev: 14.04

TODO: I am unclear if test and staging have 12.04 or 14.04

#### Download an ISO image from Ubuntu

I went here:  
https://help.ubuntu.com/community/Installation/MinimalCD

And selected this image from the list:  
Ubuntu 14.04 "Trusty Tahr" Minimal CD 37MB  
64-bit PC (amd64, x86_64)  
(MD5: 7297321c2fa6424417a548c85edd6e98, SHA1: e1e074b4302898698977c08013e0afe5c06245e2)  

#### Run through installer in VirtualBox console

I made a folder in Documents called "VirtualBox Installers" and put the downloaded ISO there.

When you first start a bare VM in VirtualBox, it will ask you if you want to attach an optical disk. You do!

Attach the ISO you downloaded from Ubuntu and let the machine start.

Follow the instructions in the installer, if I didn't specify a choice either use the default or your best judgement.

**Ubuntu Installer Options**

* Mostly defaults and obvious choices about time zone etc.
* Admin user: ubuntu
* Admin password: password
* For software installs selected only:
	* Basic Ubuntu Server
	* Open SSH Server


### System configuration

These are all system level configuration changes to make this all work nicely in our environment and for the purpose of running local VirtualBox VMs for development.

#### Apparently DNS in our office isn't so great

In testing the first couple VMs I built, I was having more issues with DNS from within a VirtualBox VM than the Mac OSX host. However, it does appear that our DNS is a little flakey in the office overall, even for the host OS. This change is sort of a shotgun fix for this issue, but should not cause any harm when running on another network.

Google has recently made available to the Internet at large a public DNS server. Usually DNS resoution is tied to your ISP due to the fact that hosting a DNS server takes some resources, but you know, Google can do whatever Google wants.

https://developers.google.com/speed/public-dns/

These changes will allow your VM to pick up an IP address from DHCP but to always use the Google public DNS servers for name resolution.

Edit this file with sudo:

```
sudo vi /etc/dhcp/dhclient.conf
```

Add this line after the commented out supersede directive around line 21:

```
supersede domain-name-servers 8.8.8.8, 8.8.4.4;
```

From the VM console, bounce the interface thusly:

```
sudo ifdown eth0
sudo ifup eth0
```

Double check the change, you should see the new DNS servers here:

```
more /etc/resolv.conf
```

#### Disable the Firewall

This should NOT be done for a production server. The assumption here is these VMs will be used on an internal network for development purposes. So, for convenience just disabling the built in Ubuntu firewall entirely.

This will turn off the internal firewall:

```
sudo ufw disable
```

#### Let mongo listen on any IP address

This is another change not at all appropriate for a production server, but since the idea here is to run these VMs with DHCP provided IP addresses, it is convenient to have mongo listen on any port.

Edit this file:

```
sudo vi /etc/mongod.conf
```

Comment out bind_ip setting around line 18.

Restart the service to pick up the change.

```
sudo service mongod restart
```

### Install System utils and other server wide dependencies

#### Odds and ends

We got to get git, make and gcc:

```
sudo apt-get install git
sudo apt-get install make
sudo apt-get install gcc

```

This is for Redis post build tests:

```
sudo apt-get install tcl
```

#### MongoDB

I followed these instructions to get MongoDB installed.

http://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/

The quick version:

```
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
echo "deb http://repo.mongodb.org/apt/ubuntu "$(lsb_release -sc)"/mongodb-org/3.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list
sudo apt-get update
sudo apt-get install -y mongodb-org
sudo service mongod start
```

After the install, check this file to make sure it is all good:

```
more /var/log/mongodb/mongod.log
```

You should see something like this near the end of the log file:

```
[initandlisten] waiting for connections on port 27017
```

#### Redis

These instructions are essentially the same as the Mac OSX install.

For this environment, I suggest bulding it as the ubuntu user, but copying the binaries with sudo.

```
wget http://download.redis.io/releases/redis-2.8.13.tar.gz
tar xvzf redis-2.8.13.tar.gz
cd redis-2.8.13
make
make test
sudo cp src/redis-server /usr/local/bin/
sudo cp src/redis-cli /usr/local/bin/
```

### Ready to Rock!

The server at this point should work in much the same way as the "bare metal" installation on Mac OSX covered in the main README.md.

I chose NOT to do a system wide install of node in order to work in a more isolated environment. If you want to know more about this process, check the Tinisi Custom Dev Server article.

You'll have to use the Google Machine to figure out how to install node on Ubuntu. Once you have node and npm, the rest of the main README.md should work fine.

Once you have node and npm installed, you should be able to follow the main README.md instructions from the "Startup Support Services" section. You will NOT need to start mondo manually, since is is installed as a service. You will need to start the redis server.

### Lather, Rinse, Repeat...

Once I had all this working, I set aside a "template" by cloning the VirtualBox VM in order to have a clean starting point for other customization.

To do this, I nicely powered down the VM, selected the machine in the list, and used the context menu to select "Clone." When prompted, I chose to do a full clone which will include the virtual hard drives. If this development environment becomes more standard here at Propeller Health, we could post these VM images somewhere for general use. In the mean time, ask Jason Grosz (that's me!) and I'll get you an image so you can skip all this manual install stuff and get down to some development.

**The VirtualBox VM I have set aside that matches this milestone is named "asthmapolis-server-v1-w-system-installs" for future reference.**
