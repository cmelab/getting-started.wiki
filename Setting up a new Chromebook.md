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