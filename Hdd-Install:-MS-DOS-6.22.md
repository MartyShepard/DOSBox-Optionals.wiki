[[images/dosbox.png]]

## Let's start with a blank DOSbox 'Optionals'.

**Important:**

* This is done with the Fork Dosbox Optionals. This cannot be done with the original Dosbox (svn) or with other forks / builds, nor is it guaranteed.

**What is needed**
* MS-DOS 6.22

***
First we start the program "imgmake.com". This is integrated in DOSbox Optionals and is located on z: \. This creates virtual images of hard disks and floppy disks. At the prompt you write:

`imgmake.com -t hd -size 50 -nofs`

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

***
After the start, the setup of MS-Dos appears. The unallocated space is configured for the hard disk.

As soon as this is confirmed, the setup wants to restart. DOSBox will then really reset and restart. As soon as this is done you can see the setup and you can now set the country.

The installation is now carried out. The diskettes are changed via Ctrl + F4 or with the menu (System Menu Icon).

***
After the installation the setup wants to start again. After the reset, we exit DOSBox Optionals and edit the Dosbox.conf.
Here we change the boot command.

	BOOT "%DISK1%" "%DISK2%" "%DISK3%" -l c

This leaves the diskette images that can be changed with Ctrl + F4 and started from C:\ .Voila a plain MS-DOS 6.22 is installed.
***

