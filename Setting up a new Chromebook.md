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

## GalliumOS ##

![Wifi Settings](http://i.imgur.com/81xDgWU.png)