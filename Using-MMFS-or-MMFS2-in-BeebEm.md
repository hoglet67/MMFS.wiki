## Introduction

This is a guide to getting MMFS or MMFS v2 working in BeebEm.

A quick word about file paths

The default installation path for BeebEm is:
```
C:\Program Files (x86)\BeebEm
```
If you change this, you'll need to adapt the below instructions.

The instuctions also refer to a second BeebEm folder created in your home directory by the BeebEm installer:
```
C:\User Files\David Banks\Documents\BeebEm
```
Obviously you will need to adapt this to match your own user name!

## Download and install the latest BeebEm (currently v4.15)

1. Download the latest release from here:
https://github.com/stardot/beebem-windows/releases

2. Click in the .exe file to install.

3. Select the default location for the installation.

## Download and install mmbeebXL.dll

1. Download mmbeebXL.zip from here:
https://stardot.org.uk/forums/download/file.php?id=63444

2. Unzip the file and copy mmbeebXL.dll to:
```
C:\Program Files (x86)\BeebEm\Hardware
```

## Configure mmbeebXL to point to a disk image

This is the most fiddly step!

If using MMFS v1, the Disk Image should be a normal BEEB.MMB file. If using MMFS v2, the Disk Image should be a raw disk image of a FAT-32 formatted SD Card. See below for how to create this disk image file.

By default, mmbeebXL looks for a disk image file called C:\BEEB.MMB. This will typically be read-only, unless you run BeebEm as Administrator, and any commands that try to write data back will fail with a MMC Write Error. So it's best to point mmbeebXL.dll to a disk image in your own user directory.

To configure mmbeebXL.dll to load the disk image file from another path, you need to create a file called mmc.cfg in the BeebEm program directory that contains just the new path (and nothing else at all, not even a carriage return!)

To create the file mmc.cfg, follow these steps:

1. Start Notepad as Administrator (using right-click Run-as-an-Administrator).

2. Type the path of your disk image file into notepad.

For MMFS v1 this should be a standard BEEB.MMB file, for example:
```
C:\Users\David Banks\Documents\beeb.mmb
```
For MMFS v2 this should be a disk image of FAT-32 formatted SD Card
```
C:\Users\David Banks\Documents\beeb.img
```
(Obviously change this to match your own User directory)

Important: just enter the file path, specifically DO NOT add a carriage return at the end!

3. Do File/Save As... and navigate to:
```
C:\Program Files (x86)\BeebEm
```
Enter mmc.cfg as the file name and click the SAVE button.

4. Exit notepad

5. Check the mmc.cfg file has been created in the correct location.

## Copy your disk image to your home directory

If using MMFS v1, the Disk Image should be a BEEB.MMB file

If using MMFS v2, the Disk Image should be a raw disk image of a FAT-32 formatted SD Card (either the whole card, or just the FAT-32 partition). You can create this file using dd in Linux (e.g. dd if=/dev/sdc1 of=beeb.img). Or in Windows use Win32DiskImager.

The disk image file can be placed anywhere you like under your home directory. Just make you have created a mmc.cfg file (in the BeebEm program directory) containing the full path. Double check this, as a single extra space or a terminating carriage-return will cause it not to work!

Important: mmbeebXL.dll is currently limited to disk images that are 2GB in size. With larger disk images, you get a Card? error. This was meant to have been fixed in the latest version of mmbeebXL.dll, but that appears not to be the case in practice.

(Sorry, it's not possible to have mmbeebXL.dll work against an actual SD card, or against a directory full of files.)

## Copy the MMFS ROM

Download the latest MMFS release zip file...

For MMFS v1, dowload it from here:
https://github.com/hoglet67/MMFS/releases

The ROM file you need is:
```
MMFS/M/MMFS.rom
```
For MMFS v2, download it from here:
https://github.com/bobbimanners/MMFS/releases

The ROM file you need is:
```
MMFS2/M/MMFS.rom
```
You need to copy this ROM to the following directory:
```
C:\User Files\David Banks\Documents\BeebEm\BeebFile\BBC
```

## Configure BeebEm

Start BeebEm

1. Select Hardware/BBC Model/BBC Model B

2. Select Hardware/Model B Floppy Controller/Select FDC Board... and choose mmbeebXL.dll

(ignore the error about not being able to find C:\beeb.mmb at this stage)

3. Select Hardware/Edit ROM Configuration, click on ROM 14 (DNFS) and press Select ROM, then navigate to BBC and select MMFS.rom then press Open. Next press Save Config, select Roms.cfg, and press SAVE (and Yes to overwrite the existing file). Finally, press OK to close the Rom Configuration Window.

4. Select Options/Save Preferences

5. Select File/Exit then restart BeebEm

## Troubleshooting

TODO
