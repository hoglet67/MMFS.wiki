Building MMFS is possible on several operating systems:
- On Linux
- On Windows 7 using the Git Bash shell
- On Windows 10 using the Linux Bash shell

All dependent tools (BeebASM 1.04 and mmb_utils) are included in the tools/ directory.

To build, run the build.sh script. The results will be in the build/ directory.

The build/ hierarchy looks like:
- build/<interface type>/<version>

The supported interface types are:
- U - User Port connected interface (most people will use this)
- M - Memory Mapped SPI interface (used only in the BeebEm emulator)
- E - Electron Plus One Printer Port connected interface

The following "User Port" versions are created:

| Name | Machine | ROM/RAM | Interface | User Port Type | Base Address |
| - | - | - | - | - | - |
| U/EMMFS   | Electron | ROM | Original | EUP user port | &FCB0 |
| U/EMMFSDB | Electron | ROM with debug output | Original | EUP user port | &FCB0 |
| U/ESWMMFS | Electron | Sideways RAM | Original | EUP user port | &FCB0 |
| U/MAMMFS  | Master | ROM | Original | Normal user port | &FE60 |
| U/MAMMFS2 | Master | ROM | Original | 6522 on the Modem port header | &FE80 |
| U/MAMMFS3 | Master | ROM | Original | 6522 on the Ethernet port header  | &FEA0 |
| U/MAMMFST | Master | ROM | TurboMMC | Normal user port | &FE60 |
| U/MMFS    | Model B | ROM | Original | Normal user port  | &FE60 | 
| U/MMFSDBG | Model B | ROM with debug output | Original | Normal user port | &FE60 |
| U/MMFST   | Model B | ROM  | TurboMMC | Normal user port | &FE60 |
| U/SWMMFS  | Model B | Sideways RAM | Original | Normal user port | &FE60 |
| U/SWMMFST | Model B | Sideways RAM | TurboMMC | Normal user port | &FE60 |

The following "Memory Mapped" versions are created:

| Name | Machine | ROM/RAM | Interface | Base Address |
| - | - | - | - | - |
| M/EMMFS   | Electron | ROM | Memory mapped | &FE18 |
| M/EMMFSDB | Electron | ROM with debug output | Memory mapped | &FE18 |
| M/ESWMMFS | Electron | Sideways RAM | Memory mapped |  &FE18 |
| M/MAMMFS  | Master | ROM | Memory mapped | &FE18 |
| M/MMFS    | Model B | ROM | Memory mapped |  &FE18 | 
| M/MMFSDBG | Model B | ROM with debug output | Memory mapped |  &FE18 |
| M/SWMMFS  | Model B | Sideways RAM | Memory mapped | &FE18 |

The following "Electron Plus One Printer Port" versions are created:

| Name | Machine | ROM/RAM | Interface | Base Address |
| - | - | - | - | - |
| M/EMMFS   | Electron | ROM | Printer port | &FC71/FC72 |
| M/EMMFSDB | Electron | ROM with debug output | Printer port | &FC71/FC72 |
| M/ESWMMFS | Electron | Sideways RAM | Printer port |  &FC71/FC72 |


To do a release build, run the release.sh script. The results will be in the releases/ directory.