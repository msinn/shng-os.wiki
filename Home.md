Welcome to the shng-os wiki!

### How to user configpath parameter

To use configpath= with a local USB drive, use /tmp/media/sda1 to get to the root of /dev/sda1 etc. USB drive might need a /os folder on it to be recognised.

> in the recovery.cmdline, i added "configpath=/tmp/media/sda1"
>
> Result: not seeing flavours in the GUI
>
> Then I tested something else:
>
> putting again supplier files on USB card, un-plugged network and tried to install again
> (as I did before, in fact)
>
> Result: basic installation worked, but my flavours files have not been found/processed


/tmp/media/sda1 only gets you to the root of your usb stick. But your configpath should be /tmp/media/sda1/os/the_os_i_use.

Edit: Flavours do work on internet downloads, but only really make sense if you host your own download server where you have control of the flavour specificaion. Maybe I'll have to add a way of adding a local flavour to an internet hosted os 🤷‍♂️ .....?

-----

> I will try with the configpath cmdline option, but I don't know what the path for the SD root is

I think it would be just /mnt (followed by /os/your-os)


> I haven't tested flavours but replacing configuration files from files stored in a directory at the root of the SD card works flawlessly! I was able to silently install recalbox from the Internet and pre-configure it with language and gamepad configuration.

-----

Yes, you are correct about the location of configpath. But this specifies an absolute folder location, so you can reference any folder you wish:

/mnt/os/ for the SD card recovery partition

/tmp/media/sda1/os/ for the USB stick, or anywhere else that is accessible.

