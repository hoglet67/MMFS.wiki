The release package is a ZIP file, containing: 

The hierarchy looks like:
```
  <interface type>/mmfs.ssd       - a SSD disk image containing all versions
  <interface type>/<version>.inf  - not important
  <interface type>/<version>.rom  - a 16KB ROM image
  <interface type>/<version>.lst  - an assembly listing for reference
```

The currently supported interface types are:
- U - User Port connected interface (most people will use this)
- T - User Port connected TurboMMC interface
- M - Memory Mapped SPI interface (used only in the BeebEm emulator)
- E - Electron Plus One Printer Port connected interface (experimental)

# User Port (normal) versions

The following User Port (normal) versions are created:

| Name | Machine | ROM/RAM | Interface | User Port Type | Base Address |
| - | - | - | - | - | - |
| U/EMMFS   | Electron | ROM | Original | EUP | &FCB0 |
| U/EMMFSDB | Electron | ROM+Debug  | Original | EUP | &FCB0 |
| U/ESWMMFS | Electron | S/W RAM | Original | EUP  | &FCB0 |
| U/ZEMMFS  | Electron | ROM & RAM | Original | EUP | &FCB0 |
| U/MAMMFS  | Master | ROM | Original | Normal  | &FE60 |
| U/MAMMFS2 | Master | ROM | Original | Modem hdr | &FE80 |
| U/MAMMFS3 | Master | ROM | Original | Ethernet hdr | &FEA0 |
| U/MMFS    | Model B | ROM | Original | Normal | &FE60 | 
| U/MMFSDBG | Model B | ROM+Debug | Original | Normal | &FE60 |
| U/SWMMFS  | Model B | S/W RAM | Original | Normal | &FE60 |
| U/ZMMFS  | Model B | ROM & RAM | Original | Normal | &FE60 |

Note: These are the versions most people will use.

Note: The "Z" versions (ROM & RAM) should be programmed into ROM, and need an open sideways RAM slot to work. On power up (and Ctrl-Break) a boot loader copies the ROM into sideways RAM. 

# User Port (TurboMMC)

The following User Port (TurboMMC) versions are created:

| Name | Machine | ROM/RAM | Interface | User Port Type | Base Address |
| - | - | - | - | - | - |
| T/EMMFS   | Electron | ROM | Original | EUP | &FCB0 |
| T/EMMFSDB | Electron | ROM+Debug  | Original | EUP | &FCB0 |
| T/ESWMMFS | Electron | S/W RAM | Original | EUP  | &FCB0 |
| T/ZEMMFS  | Electron | ROM & RAM | Original | EUP | &FCB0 |
| T/MAMMFS  | Master | ROM | Original | Normal  | &FE60 |
| T/MAMMFS2 | Master | ROM | Original | Modem hdr | &FE80 |
| T/MAMMFS3 | Master | ROM | Original | Ethernet hdr | &FEA0 |
| T/MMFS    | Model B | ROM | Original | Normal | &FE60 | 
| T/MMFSDBG | Model B | ROM+Debug | Original | Normal | &FE60 |

(T/SWMMFS and T/ZMMFS not currently available to to space constraints)

# Memory Mapped SPI versions

The following Memory Mapped SPI versions are created:

| Name | Machine | ROM/RAM | Interface | Base Address |
| - | - | - | - | - |
| M/EMMFS   | Electron | ROM | Memory mapped | &FE18 |
| M/EMMFSDB | Electron | ROM+Debug | Memory mapped | &FE18 |
| M/ESWMMFS | Electron | S/W RAM | Memory mapped |  &FE18 |
| M/ZEMMFS  | Electron | ROM & RAM | Memory mapped | &FE18 |
| M/MAMMFS  | Master | ROM | Memory mapped | &FE18 |
| M/MMFS    | Model B | ROM | Memory mapped |  &FE18 | 
| M/MMFSDBG | Model B | ROM+Debug | Memory mapped |  &FE18 |
| M/SWMMFS  | Model B | S/W RAM | Memory mapped | &FE18 |
| M/ZMMFS   | Model B | ROM & RAM | Memory mapped | &FE18 |

Note: These versions should not be used on real hardware. They are for use in BeebEm only. Even then, you will probably struggle to get them to work! For more info, see [here](http://www.stardot.org.uk/forums/viewtopic.php?p=131428#p131428).

# Electron Plus One Printer Port versions

The following Electron Plus One Printer Port versions are created:

| Name | Machine | ROM/RAM | Interface | Base Address |
| - | - | - | - | - |
| M/EMMFS   | Electron | ROM | Printer port | &FC71/FC72 |
| M/EMMFSDB | Electron | ROM + debug | Printer port | &FC71/FC72 |
| M/ESWMMFS | Electron | S/W RAM | Printer port |  &FC71/FC72 |

Note: These are currently experimental. Please report any issues here:
- [Simple Electron MMC Interface](http://www.stardot.org.uk/forums/viewtopic.php?f=3&t=12737)