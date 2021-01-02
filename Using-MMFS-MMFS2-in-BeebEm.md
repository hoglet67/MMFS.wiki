
Here's a quick outline of the steps involved.

## Download and install latest BeebEm (currently v4.15)

https://github.com/stardot/beebem-windows/releases

Select the default location for the installation.

## Download and install mmbeebXL.dll

Use the version here:
https://stardot.org.uk/forums/download/file.php?id=63444

Unzip the file, and copy it to
```
C:\Program Files (x86)\BeebEm\Hardware
```

## Configure mmbeebXL to point to a disk image

If using MMFS v1, the Disk Image should be a BEEB.MMB file

If using MMFS v2, the Disk Image should be a raw disk image of a FAT-32 formatted SD Card (either the whole card, or just the FAT-32 partition).

By default, mmbeebXL looks for a disk image called C:\BEEB.MMB.

This will typically be read-only, unless you run BeebEm as Administrator, and any commands the try to write data back will fail.

It's best to relocate this to point to a file in your own user directory.

To tell mmbeebXL.dll to load the disk image from another path, you need to create a file called mmc.cfg in the BeebEm program directory that contains just the new path (and nothing else at all, not even a carriage return).

To create the file mmc.cfg, first start Notepad as Administrator (using right-click Run-as-Administrator).

Type the new path to your disk image file.

For MMFS v1 this should be a standard BEEB.MMB file, for example:
```
C:\Users\David Banks\Documents\beeb.mmb
```

For MMFS v2 this should be a disk image of FAT-32 formatted SD Card
```
C:\Users\David Banks\Documents\beeb.img
```
Again, just enter the file path, DO NOT add a carriage return at the end!

Then do File/Save As..

Navigate to:
```
C:\Program Files (x86)\BeebEm
```

Enter mmc.cfg as the file name and cloick the SAVE button.

## Copy your disk image to your Documents directory

If using MMFS v1, the Disk Image should be a BEEB.MMB file

If using MMFS v2, the Disk Image should be a raw disk image of a FAT-32 formatted SD Card (either the whole card, or just the FAT-32 partition). You can create this file using dd in Linux (e.g. dd if=/dev/sdc1 of=beeb.img). Or in Windows use Win32DiskImager.

(It's not possible to have mmbeebXL.dll work against an actual SD card, or against a directory full of files.)

## Copy the MMFS ROM into BeebEm

Download the latest MMFS release zip file

For MMFS v1, dowload from here:
https://github.com/hoglet67/MMFS/releases

the ROM file you need is:
MMFS/M/MMFS.rom

For MMFS v2, download from here:
https://github.com/bobbimanners/MMFS/releases

the ROM file you need is:
MMFS2/M/MMFS.rom

You need to copy this ROM to the following directory:
```
C:\User Files\David Banks\Documents\BeebEm\BeebFile\BBC
```

## Configure BeebEm

Start BeebEm

1. Select Hardware/BBC Model/BBC Model B

2. Select Hardware/Model B Floppy Controller/Select FDC Board... and choose mmbeebXL.dll

3. Select Hardware/Edit ROM Configuration, click on ROM 14 (DNFS) and press Select ROM, then navigate to BBC and select MMFS.rom then press Open. Next press Save Config, select Roms.cfg, and press SAVE (and Yes to overwrite the existing file). Finally, press OK to close the Rom Configuration Window.

4. Select Options/Save Preferences

5. Select File/Reset












1. Download


- Select Hardware/BBC Model B
- Select Model 