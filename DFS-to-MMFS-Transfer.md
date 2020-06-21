It is a common requirement to copy discs between SD CARD and Physical Floppies.

This is an open-source project and comes with no warranty as normal but there is a bigger issue with disc copying:

YOU CAN GET THE SOURCE AND DESTINATION **WRONG**. The software can work perfectly but with disastrous consequences if you overwrite something precious.

BEWARE!

MMFS does the copying with a small BBC Basic program which has the following features:
* discovers the ROM numbers of DFS and MMFS
* prompts for disk numbers
* copies 8 tracks at a time
* Has good error handling

The programs are provided in a .ssd image which is part of the MMFS release and can be downloaded from the release zip and placed in a spare slot (disk) on your SDCARD.

## IDTOM
This copies from floppies to SD Card. This is great for archiving your precious floppy disks or using them on an emulator of BEEB FPGA.

## IMTOD
This copies from SD card to floppies. This can be good for fixing broken floppies.

