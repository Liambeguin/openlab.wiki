<!-- 
  -- first_steps.md
  -- Created on: Aug 11, 2014
  -- 	Author: liam <liambeguin.at.gmail.com>	
  -->
  
#Getting started
Go to your project directory and create a build folder than will contain all the binary files.
	
	$ cd <project_dir> && mkdir build.<platform> && cd build.<platform>

Then build the binary files	

	$ cmake .. -DPLATFORM=<platform>
	-- The CXX compiler identification is GNU 4.7.3
	-- Check for working CXX compiler: /usr/bin/c++
	-- Check for working CXX compiler: /usr/bin/c++ -- works
	-- Detecting CXX compiler ABI info
	-- Detecting CXX compiler ABI info - done
	-- Could NOT find Doxygen (missing:  DOXYGEN_EXECUTABLE) 
	-- Configuring done
	-- Generating done
	-- Build files have been written to: <project_dir>/build.<platform>

	
	$ make test_leds
	
To transfer the file to the MCU

	$ make flash_test_leds
		
	
####Troubleshooting
if you get :

```bash
$ cmake .. -DPLATFORM=<platform>
-- The CXX compiler identification is unknown
CMake Error: your CXX compiler: "CMAKE_CXX_COMPILER-NOTFOUND" was not found.  
Please set CMAKE_CXX_COMPILER to a valid compiler path or name.
-- Could NOT find Doxygen (missing:  DOXYGEN_EXECUTABLE) 
-- Configuring incomplete, errors occurred!
```
you may be missing *g++* or *build-essential*

	$ sudo apt-get install g++ build-essential



#Project organisation
For clarity and efficiency, the project is organized in different folders : 

* __" appli "__ is the application folder it contains all the code used in the 
different executables. 

* __" build.* "__ is where all the generated code goes there usually is a 
folder for each platform. 

* __" doc "__ is where is generated the doxygen documentation. 

* __" drivers "__ is where the microcontroller specific code is. This is where 
you go to find low level functions to use in your *periph* code (such as 
read/write on uart, spi, i2c, ... ). 

* __"lib"__ is where the high level code is written (such as printf functions, 
...). It contains no hardware-specific code ! 

* __"os"__ contains all the [FreeRTOS](http://www.freertos.org/) code.
 *FreeRTOS* is the Operating system we can use in our applications. 

* __"periph"__ is where you write hardware-specific code that is not part of 
your MCU. 

* __"platform"__ is where all the code specific to your board is written 
(ex: where is connected the green LED, which pins are used on UART1, ... ). 

* __"tools"__ is where you put the tools you use on the computer to edit files
or what ever else you could do ...  

