# THIS PAGE IS OUT OF DATE AND NEEDS UPDATING #

This page describes version 1.44 (and later) releases.

The release package is a ZIP file, folders for each supported interface type:
```
  <interface type>/mmfs.ssd       - a SSD disk image containing all versions
  <interface type>/<version>.inf  - not important
  <interface type>/<version>.rom  - a 16KB ROM image
  <interface type>/<version>.lst  - an assembly listing for reference
```

The currently supported interface types are:
- U - User Port connected "Original" interface (most people will use this)
- T - User Port connected "TurboMMC" interface
- M - Memory Mapped SPI interface (used only in the BeebEm emulator)
- E - Electron Plus One Printer Port connected interface (experimental)
- P - BBC Printer Port connected interface (experimental)

# User Port (Original) versions

The following User Port (Original) versions are created:

| Name | Machine | ROM/RAM | PAGE | User Port Type | Base Address |
| - | - | - | - | - | - |
| U/EMMFS   | Electron | ROM | &1900 | EUP | &FCB0 |
| U/EMMFSDB | Electron | ROM+Debug  | &1900 | EUP | &FCB0 |
| U/ESWMMFS | Electron | S/W RAM | &E00 | EUP  | &FCB0 |
| U/ZEMMFS  | Electron | ROM+RAM | &E00 | EUP | &FCB0 |
| U/MAMMFS  | Master | ROM | &E00 | Normal  | &FE60 |
| U/MAMMFS2 | Master | ROM | &E00 | Modem hdr | &FE80 |
| U/MAMMFS3 | Master | ROM | &E00 | Ethernet hdr | &FEA0 |
| U/SWMMFS+ | Model B+ | ROM | &E00 | Normal | &FE60 |
| U/MMFS    | Model B | ROM | &1900 | Normal | &FE60 | 
| U/MMFS2   | Model B | ROM | &1900 | Other | &FE80 | 
| U/MMFS3   | Model B | ROM | &1900 | Other | &FEA0 | 
| U/MMFSDBG | Model B | ROM+Debug | &1900 | Normal | &FE60 |
| U/SWMMFS  | Model B | S/W RAM | &E00 | Normal | &FE60 |
| U/ZMMFS  | Model B | ROM & RAM | &E00 | Normal | &FE60 |

Note: These are the versions most people will use.

Note: The "Z" versions (ROM & RAM) should be programmed into ROM, and need an open sideways RAM slot to work. On power up (and Ctrl-Break) a boot loader copies the ROM into sideways RAM. 

# User Port (TurboMMC)

The following User Port (TurboMMC) versions are created:

| Name | Machine | ROM/RAM | PAGE | User Port Type | Base Address |
| - | - | - | - | - | - |
| T/EMMFS   | Electron | ROM | &1900 | EUP | &FCB0 |
| T/EMMFSDB | Electron | ROM+Debug  | &1900 | EUP | &FCB0 |
| T/ESWMMFS | Electron | S/W RAM | &E00 | EUP  | &FCB0 |
| T/ZEMMFS  | Electron | ROM & RAM | &E00 | EUP | &FCB0 |
| T/MAMMFS  | Master | ROM | &E00 | Normal  | &FE60 |
| T/MAMMFS2 | Master | ROM | &E00 | Modem hdr | &FE80 |
| T/MAMMFS3 | Master | ROM | &E00 | Ethernet hdr | &FEA0 |
| T/SWMMFS+ | Model B+ | ROM | &E00 | Normal | &FE60 |
| T/MMFS    | Model B | ROM | &1900 | Normal | &FE60 | 
| T/MMFS2   | Model B | ROM | &1900 | Other | &FE60 | 
| T/MMFS3   | Model B | ROM | &1900 | Other | &FEA0 | 
| T/MMFSDBG | Model B | ROM+Debug | &1900 | Normal | &FE60 |
| T/SWMMFS | Model B | S/W RAM | &E00 | Normal | &FE60 |
| T/ZMMFS  | Model B | ROM & RAM | &E00 | Normal | &FE60 |

# Memory Mapped SPI versions

The following Memory Mapped SPI versions are created:

| Name | Machine | ROM/RAM | PAGE | Base Address |
| - | - | - | - | - |
| M/EMMFS   | Electron | ROM | &1900 | &FE18 |
| M/EMMFSDB | Electron | ROM+Debug | &1900 | &FE18 |
| M/ESWMMFS | Electron | S/W RAM | &E00 |  &FE18 |
| M/ZEMMFS  | Electron | ROM & RAM | &E00 | &FE18 |
| M/MAMMFS  | Master | ROM | &E00 | &FE18 |
| M/SWMMFS+ | Model B+ | ROM | &E00 | &FE18 |
| M/MMFS    | Model B | ROM | &1900 |  &FE18 | 
| M/MMFSDBG | Model B | ROM+Debug | &1900 |  &FE18 |
| M/SWMMFS  | Model B | S/W RAM | &E00 | &FE18 |
| M/ZMMFS   | Model B | ROM & RAM | &E00 | &FE18 |

Note: These versions should not be used on real hardware. They are for use in BeebEm only. Even then, you will probably struggle to get them to work! For more info, see [here](http://www.stardot.org.uk/forums/viewtopic.php?p=131428#p131428).

# Electron Plus One Printer Port versions

The following Electron Plus One Printer Port versions are created:

| Name | Machine | ROM/RAM | PAGE | Base Address |
| - | - | - | - | - |
| E/EMMFS   | Electron | ROM | &1900 | &FC71/FC72 |
| E/EMMFSDB | Electron | ROM + debug | &1900 | &FC71/FC72 |
| E/ESWMMFS | Electron | S/W RAM | &E00 |  &FC71/FC72 |

Note: The Electron printer port versions are currently experimental. Please report any issues here:
- [Simple Electron MMC Interface](http://www.stardot.org.uk/forums/viewtopic.php?f=3&t=12737)

# Beeb Printer Port versions

The following Beeb Printer Port versions are created:

| Name | Machine | ROM/RAM | PAGE | Base Address |
| - | - | - | - | - |
| P/MAMMFS  | Master | ROM | &E00 | &FE60 |
| P/SWMMFS+ | Model B+ | ROM | &E00 | &FE60 |
| P/MMFS    | Model B | ROM | &1900 | &FE60 | 
| P/MMFSDBG | Model B | ROM+Debug | &1900 | &FE60 |
| P/SWMMFS  | Model B | S/W RAM | &E00 | &FE60 |
| P/ZMMFS  | Model B | ROM & RAM | &E00 | &FE60 |

Note: The Beeb printer port versions are currently experimental. Please report any issues here:
- [MMFS SD Card on the BBC B Printer Port?](https://stardot.org.uk/forums/viewtopic.php?f=3&t=17827)