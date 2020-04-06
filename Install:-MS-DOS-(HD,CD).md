[[images/MSDOS622/slp_000.png]]

## Let's start with a blank DOSbox 'Optionals'.

**Important:**

* This is done with the Fork Dosbox Optionals. This cannot be done with the original Dosbox (svn) or with other forks / builds, nor is it guaranteed.
* You can use this installation procedure as for any MS-DOS installation.

**What is needed**
* MS-DOS 6.22

***

[[images/MSDOS622/dosbox_000.png]]

First we start the program "imgmake.com". This is integrated in DOSbox Optionals and is located on z: \. This creates virtual images of hard disks and floppy disks. At the prompt you write:

`imgmake.com -t hd -size 50 -nofs`

[[images/MSDOS622/dosbox_001.png]]

Now the image was created in the same directory where Dosbox is. Important: no master boot record is written with the -nofs (No Filesystem). This will be done later with the setup of MSDos 6.22 itself.


***
Next we have to edit the Dosbox.conf (configuration file). By default this is in the same directory as DOSbox Optionals or in the subdirectory .\Data\ .

Example DOSbox.conf Section:


	[autoexec]

	SET HD_DIR=.\
	SET DD_DIR=.\

	SET DISK1=%DD_DIR%\MS-DOS 6.22 (1von3).IMA
	SET DISK2=%DD_DIR%\MS-DOS 6.22 (2von3).IMA
	SET DISK3=%DD_DIR%\MS-DOS 6.22 (3von3).IMA	

	IMGMOUNT A "%DISK1%" "%DISK2%" "%DISK3%" -t floppy

	SET HDIMG1=DosboxHDD.img

	IMGMOUNT C "%HD_DIR%\%HDIMG1%" -t autohdd

	BOOT "%DISK1%" "%DISK2%" "%DISK3%" -l a

ImgMount Command:
With the autohdd switch, DOSBox Optionals reads the hard drives geometry itself. The size does not have to be specified in CHS. Also makes it easier to replace different hard disk images under different configurations.

Boot Command:
With the boot command, all images must be mounted and start with the inserted floppy disk in drive A:.

[[images/MSDOS622/boot_000.png]]

***

[[images/MSDOS622/boot_002.png]]

After the start, the setup of MS-Dos appears. The unallocated space is configured for the hard disk.

[[images/MSDOS622/boot_005.png]]

As soon as this is confirmed, the setup wants to restart. DOSBox will then really reset and restart. As soon as this is done you can see the setup and you can now set the country.

[[images/MSDOS622/boot_008.png]]

The installation is now carried out. The diskettes are changed via Ctrl + F4 or with the menu (System Menu Icon).

[[images/MSDOS622/boot_010.png]]

***

[[images/MSDOS622/boot_012.png]]

After the installation the setup wants to start again. After the reset, we exit DOSBox Optionals and edit the Dosbox.conf.
Here we change the boot command.

	BOOT "%DISK1%" "%DISK2%" "%DISK3%" -l c

This leaves the diskette images that can be changed with Ctrl + F4 and started from C:\ .Voila a plain MS-DOS 6.22 is installed.

[[images/MSDOS622/boot_013.png]]

***

### Optional: Add a Hardrive D:

Create another HD with imgmake.com. For example at the prompt. You write:

`imgmake.com -t hd -size 100 -nofs HDExtended.img`

This creates the 100mb virtual hard disk "HDExtended.img" in the DOSBox directory. Now the DOSBox configuration has to be adjusted.

[[images/MSDOS622/dosbox_002.png]]

Example DOSbox.conf Section:


	[autoexec]

	SET HD_DIR=.\
	SET DD_DIR=.\

	SET DISK1=%DD_DIR%\MS-DOS 6.22 (1von3).IMA
	SET DISK2=%DD_DIR%\MS-DOS 6.22 (2von3).IMA
	SET DISK3=%DD_DIR%\MS-DOS 6.22 (3von3).IMA	

	IMGMOUNT A "%DISK1%" "%DISK2%" "%DISK3%" -t floppy

	SET HDIMG1=DosboxHDD.img
	SET HDIMG2=HDExtended.img

	IMGMOUNT C "%HD_DIR%\%HDIMG1%" -t autohdd
	IMGMOUNT D "%HD_DIR%\%HDIMG2%" -t autohdd

	BOOT "%DISK1%" "%DISK2%" "%DISK3%" -l c

[[images/MSDOS622/boot_018.png]]

Start DOSBox now. At the prompt you write "fdisk". Change the hard drive with option [5] and then with option [2] to select the 2nd hard drive. 

[[images/MSDOS622/boot_019.png]]
[[images/MSDOS622/boot_020.png]]

As soon as the hard disk has been selected it goes back to the main menu. Option [1] and then option [1] initialize the hard disk. Back to the main menu and exit fdisk.

[[images/MSDOS622/boot_022.png]]

A restart is now required.

[[images/MSDOS622/boot_023.png]]

After restarting with "Format D:" at the prompt will be Format the new hard disk. Congratulations. You have included another hard disk.

### Optional: Add a CDROM:
In order to set up a virtual CD-ROM drive, the following must be done. Change the DOSbox configuration. Turn on the first and second IDE channels.

Example DOSbox.conf Section:

        [ide, primary]
        enable                 = true
        ISA-PNP Enumerate IDE  = false
        IDE IRQ                = 0
        IDE Base               = 0
        IDE Base (alt)         = 0
        Int13FakeIO            = false
        Int13Fakev86IO         = false
        Enable PIO32           = false
        Ignore PIO32           = false
        CDROM Spinup Time      = 0
        CDROM Spindown Timeout = 0
        CDROM Insertion Delay  = 0

        [ide, secondary]
        enable                 = true
        ISA-PNP Enumerate IDE  = false
        IDE IRQ                = 0
        IDE Base               = 0
        IDE Base (alt)         = 0
        Int13FakeIO            = false
        Int13Fakev86IO         = false
        Enable PIO32           = false
        Ignore PIO32           = false
        CDROM Spinup Time      = 0
        CDROM Spindown Timeout = 0
        CDROM Insertion Delay  = 0

Next, the hard drive and CD Rom drive must be set in the Autoexec section. Furthermore, you should have copied a CD into the DOSBox directory. This is set with imgmount. Without a preset drive letter with imgmount, the CD-Rom driver would not recognize a CD in DOSbox

Example DOSbox.conf Section:

	[autoexec]

	SET HD_DIR=.\
	SET DD_DIR=.\
	SET CD_DIR=.\

	SET DISK1=%DD_DIR%\MS-DOS 6.22 (1von3).IMA
	SET DISK2=%DD_DIR%\MS-DOS 6.22 (2von3).IMA
	SET DISK3=%DD_DIR%\MS-DOS 6.22 (3von3).IMA	

	IMGMOUNT A "%DISK1%" "%DISK2%" "%DISK3%" -t floppy

	SET HDIMG1=DosboxHDD.img
	SET HDIMG2=HDExtended.img
	SET CDROM1=GAME1.CUE

	IMGMOUNT C "%HD_DIR%\%HDIMG1%" -t autohdd ide 1
	IMGMOUNT D "%HD_DIR%\%HDIMG2%" -t autohdd ide 1s

	IMGMOUNT E "%CD_DIR%\%CDROM1%" -t cdrom ide 2

	BOOT "%DISK1%" "%DISK2%" "%DISK3%" -l c

Ok, next thing is going to be a bit tricky. MS-DOS 6.22 with its 3 floppy disks does not have a CD-ROM driver. At that time MS assumed that every CDROM drive had its own driver. So we won't find any on the diskettes.

Possibility bring the MSCDex 1.25 installation disk.
You can find it here: [MSCDEX 1.25](https://winworldpc.com/product/ms-cd-extensions-msc/125)

The floppy disk is integrated into the Autoexec as follows.

Example DOSbox.conf Section:

	[autoexec]

	SET HD_DIR=.\
	SET DD_DIR=.\
	SET CD_DIR=.\

	SET DISK1=%DD_DIR%\MS-DOS 6.22 (1von3).IMA
	SET DISK2=%DD_DIR%\MS-DOS 6.22 (2von3).IMA
	SET DISK3=%DD_DIR%\MS-DOS 6.22 (3von3).IMA	
	SET DISK4=%DD_DIR%\Disk01.IMG

	IMGMOUNT A "%DISK1%" "%DISK2%" "%DISK3%" "%DISK4%" -t floppy

	SET HDIMG1=DosboxHDD.img
	SET HDIMG2=HDExtended.img
	SET CDROM1=GAME1.CUE

	IMGMOUNT C "%HD_DIR%\%HDIMG1%" -t autohdd ide 1
	IMGMOUNT D "%HD_DIR%\%HDIMG2%" -t autohdd ide 1s

	IMGMOUNT E "%CD_DIR%\%CDROM1%" -t cdrom ide 2

	BOOT "%DISK1%" "%DISK2%" "%DISK3%" "%DISK4%" -l c

After starting DOSBox we change the floppy disk to drive A:\. In the window title you can see which diskette is currently in drive A:\. With install it continues. Once everything is installed, we write "Edit config.sys". It should look like this.

[[images/MSDOS622/boot_026.png]]

[[images/MSDOS622/boot_028.png]]

[[images/MSDOS622/boot_029.png]]

The Autoexec.bat:

[[images/MSDOS622/boot_030.png]]

Now let's start DOSBox and wait? A CD-ROM drive. :)

[[images/MSDOS622/boot_032.png]]

Tip: up to 20 CDROM images can be connected in series just like the floppy disks in the Autoexec section. These are then changed with CTRL+F3.

### Optional: German Keyboard and "\\" (Backslash) dilemma
Edit the Autoexec.bat (on the Virtual Drive not the section) and Remove or comment out: 

	KEYB GR,,C:\DOS\KEYBOARD.SYS

The backslash works as before.