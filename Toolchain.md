#Building the toolchain

There is no need to build the tool chain, this SDK include already built Windows compatible exe programs
that are ready to run. Just download the SDK zip file and un-zip it into any folder location. The compiler,
linker and everything else will be in the sdk subfolder. 

The directory tree of the SDK zip file is as follows:

Directory tree:
-

	ESP8266 +
	        |
	        +-- codeditor   Simple code editor and make tool in one
	        |
	        +-- docs	ESP8266 and sdk documents
	        |   |
	        |   +--design	Example Schematics and module PCB's 
	        |
	        +-- espflashy	ESP8266 Terminal and Flashing tool 
	        |
	        +-- espfsmaker  ESPF File system tool
	        |
	        +-- examples	A number of examples ready to go
	        |
	        +-- sdk		Compiler, linker, libs etc.



The main tooles are the codeditor which is like a mini-IDE (integrated development environment),
the espflashy tool is a combination terminal program and ESP8266 flashing program.

If you want to run on a linux machine or build it yourself, there are a lot of good reference, I would 
recommend starting with the [ESO8266](http://www.esp8266.com) web site.


```

Next step: [[Building]]