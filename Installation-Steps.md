soon

https://forums.apps4flip.com/d/693-instructions-for-installing-a-kosher-rom-on-tcl-flip2classic-t408dl
https://www.reddit.com/r/dumbphones/comments/zazwdl/tcl_flip_4g_guide_for_codes_loading_apps/

# Important
I, nor NeutronScott or others are responsible for anything that goes wrong with your device. Do this at your own risk.

First off, you're going to need to enable ADB. That is done by entering `*#*#33284#*#*`. Once you have entered that and ADB is enabled, we can start the fastboot.

## Step 1 - Fastboot

Download my pre-reqs, or download them manually
.
Download either neutronscott recovery, or magisk and insert it in the ADB Directory

Download the VB Meta files + AutoBooter and put them in your ADB directory

Install the fasboot (mtk) drivers and reboot


## Step 2 - Flashing

Turn off and plug in your flip 2

Open the Auto Booter by opening a terminal and running it by dragging the file over. In this case, I am using `./mtkfastboot.exe`

Open your instance of ADB and wait until the Auto Booter connects and puts your device onto the Fast Boot screen.

In adb type `fastboot flashing unlock`

Next, press the `Vol +Up` key to unlock the bootloader

Now that your bootloader is unlocked, you need to run these commands 

`fastboot flash --disable-verity --disable-verification vbmeta vbmeta.bin`

`fastboot flash --disable-verity --disable-verification vbmeta_system vbmeta_system.bin`

`fastboot flash --disable-verity --disable-verification vbmeta_vendor vbmeta_vendor.bin`

### Now that you have access to the device fully, you will be able to flash the neutronscott images.

Run `fastboot flash boot [your ns image].bin`

## Step 3 - Setup



## Installation Q/As

[Onto the next page](https://github.com/HSBERG/TCL-FLIP-2-GUIDE/wiki/Post%E2%80%90Install-steps)
