# MMFS

The following commands will select MMFS as the current filesystem:
* *MMFS
* *DISK
* *DISC

# DFS Compatible Commands

The following commands work as per Acorn DFS 2.x:
* *ACCESS
* *BACKUP
* *CLOSE
* *COMPACT
* *COPY
* *DELETE
* *DESTROY
* *DIR
* *DRIVE
* *ENABLE
* *EX
* *FORM
* *FREE
* *INFO
* *LIB
* *MAP
* *RENAME
* *TITLE
* *VERIFY
* *WIPE

The following commands work as per Acorn DFS 2.x Utilities:

* *BUILD
* *DUMP
* *LIST
* *ROMS
* *TYPE

See http://chrisacorns.computinghistory.org.uk/docs/Acorn/Manuals/Acorn_DiscSystemUGI2.pdf

# DUTILS Commands

The DUTILS commands replicate manual tasks such as inserting a disk into a drive.

A list of the commands can be displayed by entering *HELP DUTILS on the command line.

## Parameters

<drv> Drive number (0 to 3)
<dno> Disk number (0 to a maximum of 510 dependent on the MMB image size)
<dsp> Disk specification, i.e. disk title (not case sensitive)
<adsp> Ambiguous disk specification, i.e. disk title terminated with optional wildcard “*”

Parameters in brackets are optional, and “/” indicates “either/or”.
Where the drive is optional, if no drive is given then the current drive (set using *DRIVE) is
assumed.

Note: If disk titles contain spaces they must be enclosed in quotes.

## Commands



### DFREE
### DOUT
### DRECAT
### DABOUT








### DIN

`DIN (<drv>) <dno>/<dsp>`

Insert specified disk into drive.

Example: 
```
*DIN 0 REVS
```
Note: A disk cannot be in more than one drive at a time. E.g. if Disk 200 is in Drive 0, and the
user enters *DIN 2 200, Disk 200 will then be in Drive 2, and “No Disk” will be in Drive 0.

### DBOOT

`DBOOT <dno>/<dsp>`

Inserts specified disk into Drive 0 and boots it (if boot option of disk set).

Example:
```
*DBOOT Planetoid
```

### DCAT

`DCAT ((<from dno>) <to dno>) (<adsp>)`

Lists disks in disk number order.

An optional disk number range and/or ambiguous disk title can be specified.

Example:

`*DCAT 10 20 R*` displays all (formatted) disks with numbers in the range 10 to
20 whose disk title begins with “R” or “r”:
```
*DCAT 10 20 R*
 12 Reversi P 13 Revs5Track P
 19 Repton3 P
3 disks found
```
Note: “P” after the disk title indicates that the disk is locked (read-only), and the number of disks
found matching any specification is given at the bottom of the list.

### DDRIVE

`DDRIVE (<drv>)`

Lists the drives and which disks are currently “inserted”, plus their status.

Example:
```
*DDRIVE
0: 99 Elite P
1: 1 My Games
2: 124 Meteors P
3: 499 Monaco P
```


To protect (lock) the disk:
*DOP P (<drive num>)

To unprotect (unlock) the disk:
*DOP U (<drive num>)

To KIll the disk:
*DOP K (<drive num>)

To Restore the disk:
*DOP R (<drive num>)

To create a New blank disk:
*DOP N (<drive num>)



### DOP P

`DOP P (<drive>)`

Protects (locks) the disk in a drive so that it is read-only.

If the drive number is omitted, the current drive is used.

Example:
```
*DOP P 0
```

### DOP U

`DOP U (<drive>)`

Unprotects (unlocks) the disk in a drive so that it can be written to.

If the drive number is omitted, the current drive is used.

Example:
```
*DOP U 0
```

### DOP K

`DOP K (<drive>)`

Marks a disk in a drive as unformatted.

*ENABLE is required before this command can be used, and the user is asked for confirmation.

If the drive number is omitted, the current drive is used.

Example:
```
*ENABLE
*DKILL 0
Kill 0 Junk Disk P : Y
```
NB: This command does not change any data on the disk “surface” and can be undone using *DRESTORE.

### DRESTORE

`DRESTORE <drive>`

Marks a previously unformatted disk as formatted.

Example:
```
*DRESTORE 483
```

### DNEW

`DNEW (<drv>)`

Finds the first unformatted disk, formats it and places it in specified drive.

Example:
```
*DNEW
Disk 100 in drive 0
```








### DFREE

`DFREE`

Displays the number of unformatted disks, and the total number of formatted and unformatted
disks.

Example:
```
*DFREE
20 of 510 disks free (unformatted)
```


### DFORM

`DFORM <dno>`

Formats the specified unformatted disk. This is similar to *DRESTORE but a blank catalogue is
written to the disk “surface”.

### DONBOOT

`DONBOOT <drv> <dno>/<dsp>`

Defines which disks are in Drives 0 to 3 when the machine is initially booted, or ‘Z’ is pressed
with the ‘Break’ key.

Example:
```
*DONBOOT 0 EXILE
DRECAT
```
Rebuilds the “Disk Table”. The disk table contains a copy of the disk title, plus the disk status
(read-only, read/write, unformatted or invalid).

The title in the disk table is updated when *TITLE is used, or a (new) disk is formatted using
*DFORM or *DNEW. However, copying a disk using *BACKUP etc. will not update the “Disk
Table”. In this case *DRECAT can be used to refresh the disk table.

### DROM

`DROM (<rom>) <fsp>`

This command loads a file into sideways ram. The optional ‘rom’ argument is a number
between 0 and 15, which designates which sideways ram bank is to be used. If rom = 0 (the
default) then the sideways ram with the highest rom number is used, if rom =1, then that with the
second highest rom number is used, etc.

This command copies a small amount of code to Page &D, and uses Pages &E and &F as a
buffer. Files must be exactly 1KB, 2KB, 4KB, 8KB or 16KB in size.
