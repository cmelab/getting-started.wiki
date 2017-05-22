1) Battery may be uncharged. Plug in the chromebook and turn it on to check it works

1) Wifi

1) Accept the TOC

1) Sign in using BSU credentials

1) Pick a picture of the doggo

1) Follow instructions for Dev Mode

1) After booting in (Can we skip the first lot of wifi/acccount login etc?

Check Dev Mode Works

1) Ctrl-Alt-T to open terminal

1) Type shell

1) Use command at https://mrchromebox.tech/static/fwscript.html to check that Fw WP (Firmware write protect) is set to ENABLED (red). This means Dev mode worked

1) Hit P to power down the chromebook

Remove Write Protect Screws

1) Remove the 10 back-plate screws, and keep them safely. The two at the top are longer than the other 8, which are identical. (image)

1) Carefully remove the back plate

1) Remove the two write protect screws (image)

1) Replace the backplate and carefully tighten the screws in an alternating star pattern to ensure even pressure on the bodyplate

1) Plug in and turn on the chromebook and use the same command as before to check that now the Fw WP is set to Disabled (white)

Install New Firmware

1) In the utility type 1 and Return

1) Type N and Return to always boot from the internal storage unless selected

1) Press Enter after completion

1) Hit 6, y, Enter to remove the ChromeOS bitmaps that show on boot

1) After completion, hit enter to return to the main menu

1) Hit 4, Enter, 1, Enter to set the boot options to Short boot delay

Create Bootable USB

1) https://galliumos.org/releases/2.1/TORRENTS/galliumos-braswell-2.1.iso.torrent

1) https://wiki.galliumos.org/Installing/Creating_Bootable_USB

Installing GalliumOS

1) Plug in the bootable USB and reboot the chromebook (Shift-R, Enter in the utility script)

1) Select the USB device from the menu that appears on boot (image)

1) The first option on the Grub Menu will take you to the live Linux environment to install the operating system. Either select it or wait for it to timeout and boot.

1) Set up the wifi as previously by selecting the wifi icon in the bottom right of the screen. This will allow updates to be downloaded and installed.

1) Double click the "Install Gallium" icon in the top left of the desktop

1) Select English and check both boxes on the next page to ensure that updates will be downloaded and third-party software can be installed.

1) Erase the disk and install Gallium (default), and select "Install Now".

1) Check that the disk is correct (image) and hit continue

1) Select the right timezone, and the English US keyboard layout

1) On the "Who are you?" screen, type the following options: (image)
* cme-lab
* Get a Futurama character name from Mike
* Password: planetexpress
Make sure the "Require my password to log in" is checked, but not "log in automatically" or "encrypt my home folder"
Press continue

1) The installation will now take place. Go get a coffee or something. When it is done, press Restart Now. You will be asked to remove the installation medium and press enter.