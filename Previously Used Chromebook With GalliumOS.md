# This machine already has GalliumOS on it, but I don't have an account or the programs I need! #



## Setting up a New Chromebook ##

To go from opening the box to running jobs on a cluster follow these steps:

* Once the device is turned on and open, connect to the wifi and create a user by with a gmail-account (your boisestate.edu account will work).

* Enable developer mode on the Chromebook by:

1. Boot into Recovery mode by holding down the Esc and Refresh keys (where F3 normally is), then quickly pressing the power button.

2. Once on the Recovery screen press Ctrl+D.

3. When the screen saying "To turn OS Verification OFF, press ENTER" press Enter.

4. When you see the "OS verification is OFF" screen, press Ctrl+D (This will need to be done every time the computer is restarted).

For a more in-depth guide on how to enable developer mode, see: <https://www.howtogeek.com/210817/how-to-enable-developer-mode-on-your-chromebook/>

5. You should now be able to log back in.

* Install CiscoAnyConnect
Navigate to the chrome web store and search for "Cisco AnyConnect".

Follow the in-app instructions for installation. 

Once installed, launch the app and click on "Add New Connection".
Then add the server address as: "bsuvpn-oncampus.boisestate.edu" or "bsuvpn-offcampus.boisestate.edu" depending on if you're on or off campus (Here we assume you have successfully been added to the vpn, if not contact Eric for VPN access).
The Server Address should be your Boise State account: "user@boisestate.edu", and now save changes.

Once the changes are saved, click on the wifi symbol in the bottom right corner of the screen, on the pop-up menu, click on the VPN option.
Under the "Cisco AnyConnect" click on "user@boisestate.edu (user)" button.

In the pop-up window, Group should be "bsuvpn", Username should be your username, then under Password put in your Boise State password and press submit.
Read and Accept the terms of the connection.

* SSH into the cluster
Open the Chromebook terminal by opening Chrome and pressing: Ctrl+Alt+T while in the Chrome window.
This should open up a crosh terminal.
In the crosh terminal type "shell" and the bash shell should start and look something like:

```
#!bash
chronos@localhost / $
```
within the bash-shell now type:
```
#!bash
$ ssh user@kestrel.boisestate.edu
```
for Kestrel (as an example).
Now put in your password (no characters will show up as you type so don't be alarmed).
It will give an RSA fingerprint and ask if you want to continue connecting.
Once connected, you should see a terminal and can now navigate through the normal bash commands.

## Installing Linux Onto the Chromebook  (recommended) ##

Linux can be installed on the Chromebook using a couple different methods. 
Here we utilize Crouton.
Complete installation instructions can be found [here](http://lifehacker.com/how-to-install-linux-on-a-chromebook-and-unlock-its-ful-509039343) or [here](https://www.howtogeek.com/162120/how-to-install-ubuntu-linux-on-your-chromebook-with-crouton/).

A short version is: 

* Download [Crouton](https://goo.gl/fd3zc).

* In Chrombook's bash shell (type Ctrl+Alt+t to open the crosh terminal then type 'shell' to start the bash shell) run the Crouton program in the Downloads directory (assuming that's where you had it save to).

```
#!bash
$ sudo sh -e ~/Downloads/crouton -t xfce
```
Here we use xfce, but there are other environments if you want to use another.

It will take approximately 15 minutes to install. 

* Start Crouton with the shell command:

```
#!bash
$ sudo startxfce4
```
which should initialize the Linux environment.

In the Linux environment you should now be able to install the desired programs on your Chromebook.

Note: I (Evan) had issues when trying to use Cisco AnyConnect within the Linux environment. I was able to get around this by connecting to the VPN while in ChromeOS which enabled me to not have to connect to it while in the Linux environment. If you are still having issues try installing the network manager openconnect package while in the Linux environment:
```
#!bash
$ sudo apt-get install network-manager-openconnect
```
and see if this resolves the issue.

# GalliumOS #

Installing GalliumOS will be covered in another tutorial.

## Create User Account ##

This guide will detail the steps required to take a Chromebook with a fresh installation of GalliumOS and turn it into science doing device!

First, log into the cme-lab account:
```
username: cme-lab
password: planetexpress
```

Then hit ```Ctrl-Alt-t``` to open a new terminal.
Then type
```
sudo adduser username
```
With ```username``` the username you wish to use. We recommend something like the first letter of your first name followed by your last name. You will then be prompted to create a password and user information. You may leave the information fields blank, see example below:
![New User Example](http://i.imgur.com/bXRYtgj.png)  

We now need to add the new user to the ```sudo``` group (super user do) so we can temporally use root permissions to make changes to our laptop.

```
sudo usermod -aG sudo username
```
Now we can log out and log back in with our new username and password. To logout, click in the lower left (looks like the aperture science logo) and then the power button in the upper right of the menu. 

## Connect to WiFi ##

Now that we are logged in as our new user, the first step is to connect to wifi. If you are a Boise State student, you can use the settings below:

![Wifi Settings](http://i.imgur.com/81xDgWU.png)


If you just needed to set up a new user account on a chromebook that has already been setup, you are done! If you are using a "fresh" chromebook, keep reading.

## New System Configuration ##
### Update System ###

Now that we have connected to the internet, lets update our system. Hit ```Ctrl-Alt-T``` to open up a terminal and type

```
sudo apt update
sudo apt dist-upgrade
```
*If you get messages about configuration files on the system being different from the package maintainer's version, choose to go with the package maintainer's version rather than the local version on the system.*

Then hit ```Y``` to continue.

### Install Essential Software ###

We now need to install some software that we will need for other packages:

NOTE:Keep adding to this list
```
sudo apt install build-essential cmake git ssh vim  network-manager-openconnect network-manager-openconnect-gnome zlib1g-dev
```


Now we will install VMD which will be used to visualize simulation trajectories.

Use this link to download VMD:

[VMD Install](https://drive.google.com/file/d/0BwrDd9rKbqideno1V0tMTFg1bmM/view?usp=sharing)

Now we can extract and install VMD:

```
#cd to download location
cd ~/Downloads/
tar -xf vmd-1.9.3.bin.LINUXAMD64-CUDA8-OptiX4-OSPRay111p1.opengl.tar.gz 
cd vmd-1.9.3/
./configure
cd src/
sudo make install
```
Now in order to read `gsd` files, we need to install a `gsd` plugin for VMD:

```
#Let's make a projects folder to keep source code organized  
cd ~
mkdir Projects
cd Projects/
git clone https://bitbucket.org/azpanag/gsd-vmd.git
cd gsd-vmd/
mkdir build && cd build
cmake ..
make install 
```

Now we have a functioning VMD + gsd reader installation.

We should also setup an ssh key so that we can use it later to log onto clusters and use `git` without having to type in a username and password, just hit enter to accept defaults:

```
ssh-keygen 
# Generating public/private rsa key pair.
# Enter file in which to save the key (/home/mhenry/.ssh/id_rsa): 
# Enter passphrase (empty for no passphrase): 
# Enter same passphrase again: 
# Your identification has been saved in /home/mhenry/.ssh/id_rsa.
# Your public key has been saved in /home/mhenry/.ssh/id_rsa.pub.
```

### Setup VPN ###

Now we need to setup the VPN:

1. Click on the bottom right WiFi glyph
2. Select edit connections
3. Then select "Add"
4. From the drop down list select the CiscoAnyconnect compatible option
(If the option does not exist, try and run `sudo service network-manager restart` in a terminal)
5. Name the connection "BSU On Campus"
6. On the gateway field enter: `bsuvpn-oncampus.boisestate.edu`
7. Click "Save"
8. Select "Add"
9. From the drop down list select the CiscoAnyconnect compatible option
10. Name the connection "BSU Off Campus"
11. On the gateway field enter: `bsuvpn-offcampus.boisestate.edu`
12. Click "Save"

Now to connect to the VPN, select the WiFi glyph in the bottom right, hover over "VPN Connections" and select the appropriate connection (`on` or `off` campus, ie, if on `eduroam` select on campus). Then enter in your boisestate username and password and click "Login". You will need to be connected to the VPN to access BSU computational resources.

### Install Dot Files ###

Clone this repo: 
```
git clone git@bitbucket.org:cmelab/getting-started.git
# If this command fails, check out this tutorial to add your ssh key to bitbucket
cd getting-started/config_files/
make
```
This should copy over all of the dot files to give you some sane defaults. Feel free to play around and customize the dot files. You may have to change some terminal settings since the default terminal doesn't work well with the vim color scheme.

### Install Conda ###

NOTE: We might move this section out if the `conda` installs take up too much room.

```
cd ~/Downloads/
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```
1. Then hit `enter` to view the license agreement.
2. Hit `q` to skip reading the license agreement (tldr; BSD 3 clause, crypto might have export restrictions)
3. Type `yes`
4. Hit `enter`to install conda in default location
5. Type `yes` to prepend your path with the conda install location

Now that `conda` is installed type `source ~/.bashrc` to start using conda. New terminal windows you open will already have `conda` in your path. To verify that the install worked, see if the output of `which python` looks something like `/home/username/miniconda3/bin/python` 


TODO:

* Test if gsd plugin works for other users
* Maybe change order to install default rc files? I can put them into /etc/skel/