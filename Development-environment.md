# BgeigieCast development

Instructions how to set up your development environment to develop and 
compile the firmware to your bGeigieCast! 

The repository has been set up so it works with the Arduino IDE, as 
well as the PlatformIO IDE.

# Clone or download the repository

Clone the [git repository](https://github.com/Safecast/bGeigieCast), use
the development branch for further development.

# PlatformIO

PlatformIO is an open-source ecosystem for IoT development. Cross-
platform IDE and unified debugger. Remote unit testing and firmware 
updates

## Install

There are two ways to install PlatformIO: together with an IDE or 
through the command line.

### PlatformIO IDE

For users that are less familiar with the command line or work on a 
Windows device, PlatformIO build their IDE on top of GitHub's Atom and 
Microsoft's Visual Studio Code – both free, open-source, and MIT 
licensed editors.

Download from the [PlatformIO IDE Download Page](https://platformio.org/platformio-ide)

*note: the PlatformIO IDEs also installs platformio command-line tools*

### Command line

For those that prefer to work in the command line, you can install 
PlatformIO with python through the package manager pip.

Open your terminal and execute the following command:
```
pip install platformio
```

## Commands

The PlatformIO IDE has all commands builtin as easy to use features, but
even with the IDE you can use the commandline to execute any command

# Arduino IDE

TODO

# Upload firmware

To upload new firmware, you can either use Over-The-Air updates (see user
manual) or use an XBee adapter board. 

## Using OTA

See [[user manual|home#update-firmware]].

## Using XBee adapter board

Uploading new firmware can also be done using an XBee adapter like the 
one in the image below. This will allow you to connect the bGeigieCast 
to your pc through USB and upload new firmware with Arduino or PlatformIO

<img src="https://raw.githubusercontent.com/Safecast/bGeigieCast/development/images/wiki/xbee_adapter.jpeg" width="350" alt="XBee adapter">

_(Image: XBee USB adapter board)_


### With PlatformIO

Using the PlatformIO IDE you can run the "upload" command.

Using command-line interface:
```
pio run --target upload --environment bGeigieCast
```

### With Arduino

Press the upload button in the Arduino IDE

# VSCodium/VSCode

Install VSCodium [Download](https://github.com/VSCodium/vscodium/releases) or install VSCode [Download](https://code.visualstudio.com/download)

Add PlatformIO extension [URL](https://platformio.org/install/ide?install=vscode)

1. Add a new project to the VSCode or VSCodium.
2. Get the code from Git and add the folder where you extracted the files to the workspace by right-clicking into the explorer sidebar.
3. Save the workspace.

Use Icons of PlatFormIO or the PlatFormIO CLI commands to test/upload the firmware.


