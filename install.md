# Installing tools

The following description is for Linux (Ubuntu and Debian) users. 
To build this project you will need : 

* [CMake](http://en.wikipedia.org/wiki/CMake) to generate Makefiles
* [Make](http://www.gnu.org/software/make/) to build binary files
* [OpenOCD](http://openocd.sourceforge.net/) to flash and debug the MCU
* [git](http://www.vogella.com/articles/Git/article.html) to version your 
code (and play with the rest of us !!)
* [arm-none-eabi](https://launchpadlibrarian.net/177524521/readme.txt) to 
compile the code form the MCU. 

__Debian__

```bash
sudo apt-get install build-essential git cmake make openocd arm-none-eabi-gcc
```

__Fedora__

```bash
sudo yum -y groupinstall "Development Tools" "Development Libraries"
sudo yum -y install git cmake make openocd arm-none-eabi-gcc-cs gcc-c++
```

__Optionals__
* eclipse (editor) or vim
* terminator (terminal allowing to split windows)
* you can also install doxygen to build source documetation 

```bash
sudo apt-get install eclipse-cdt terminator doxygen vim
```

## Get the compiler from the sources 

If the *apt-get* install didn't work, you can 
[download](https://launchpad.net/gcc-arm-embedded/+download) the latest 
__arm-none-eabi__ compiler (the one ending with *-linux.tar.bz2*). 
Extract this file to your *install_folder* and edit your $PATH to add your 
folder : 

```bash
nano ~/.bashrc
```
and add 
```PATH="<path to install_folder>/gcc-arm-none-eabi-<version>/bin:$PATH"``` 
to the file. 

## Get the code

To get the code from the repository just clone it with the following commands

```bash
mkdir ~/dev/ && cd ~/dev/
git clone ${address_of_the_repo} 
```

*note: you're going to need to add a ssh key to your account*


## Troubleshooting
### Compiler Version Test

```bash	
arm-none-eabi-gcc --version
```
	The output should be something similar to : 
	
```bash	
arm-none-eabi-gcc (GNU Tools for ARM Embedded Processors) 4.7.4 20130913 (release) [ARM/embedded-4_7-branch revision 202601]
Copyright (C) 2012 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```		
		
If you get:

	arm-none-eabi-gcc: No such file or directory

You need to install the 32-Bit libraries are missing:
	
	sudo apt-get install ia32-libs
		
### OpenOCD interface test

	openocd -c interface_list
The output should be something similar to :


	Open On-Chip Debugger 0.8.0 (2014-05-10-19:59)
	Licensed under GNU GPL v2
	For bug reports, read
		http://openocd.sourceforge.net/doc/doxygen/bugs.html
	The following debug interfaces are available:
	1: parport
	2: dummy
	3: ftdi
	4: usb_blaster
	5: amt_jtagaccel
	6: ep93xx
	7: at91rm9200
	8: gw16012
	9: usbprog
	10: jlink
	11: vsllink
	12: rlink
	13: ulink
	14: arm-jtag-ew
	15: buspirate
	16: remote_bitbang
	17: hla
	18: osbdm
	19: opendous
	20: aice
	21: bcm2835gpio
	22: cmsis-dap
	Error: Debug Adapter has to be specified, see "interface" command
	in procedure 'init'

Check if you have **stlink** and **ft2232** interfaces (or **ftdi** if you are
using 0.8.0 or later). If you don't, install OpenOCD by compiling sources.  
	
**openOCD** can be built from sources for an advanced configuration. 
[Download](http://sourceforge.net/projects/openocd/files/openocd/) the latest 
version, extract the file to your *install_folder*. Then : 

	# -- Installing dependencies --
	sudo apt-get install libftdi-dev libusb-1.0-0-dev
	
	cd <install_folder>

	# -- Checking configuration, setting options and building source files 
	./configure --enable-maintainer-mode --enable-ft2232_libftdi --enable-stlink

Refer to the __README__ file in your *install_folder* to add __ftdi__ interface and for more options.
	
	make && sudo make install && make clean

if you still don't have the good interfaces maybe the **Downloading and 
Installing OpenOCD** section of this 
[tutorial](http://hertaville.com/2013/09/02/stm32f0discovery-part-1-linux/) 
may help... (a bit outdated... )

### openOCD and non-root users

If you have to sudo to run `make reset`, check the permissions on /dev/ttyUSB* 

	$ ls -l /dev/ttyU*
	crw-rw-r-- 1 root dialout 188, 0 Mar 18 21:55 /dev/ttyUSB0
	crw-rw-r-- 1 root dialout 188, 1 Mar 18 21:55 /dev/ttyUSB1

On fedora, you have to make sure group ownership is set to **dialout** (could be _devplug_ in Ubuntu). If this is not the case, you have to install a new udev rule and reboot. 
the rule should be in the tools/ folder of the repo. 

**Fedora**

	$ cp tools/99-openocd.rules /etc/udev/rules.d/
	$ reboot

**Ubuntu**

	$ cp tools/99-openocd.rules_ubuntu /etc/udev/rules.d/
	$ reboot

