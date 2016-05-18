This assumes you have the [[Toolchain]] downloaded and un-zipped. 
(Note that compiling to support OTA upgrades is beyond the scope of this tutorial.)

## Wifi Scan Example
```
Go to the folder you un-zipped the SDK into, which we will call root. So if 
you loaded it into c:/dev/esp8266 then everything wil be relative to that in this
discussion, so for example, root/examples/scanner is c:/dev/esp8266/examples/scanner 
double click on the file scanner.cef, if this is the first time you have done anything
then windows will not know what the .cef file extension is, so when Windows pops up 
and says "Windows can't open this file:" click on "select a program..."
Then select browse, make sure the check box "Always use the selected program..."
is checked. Then navigate to the codeditor subfolder that you just unzipped,
(root/codeditor) select codeditor.exe.

From now on when you are doing examples or other projects, you just double click 
on the .cef file and pick right up where you left off.  

```
Now simply use the project bar to the right, and navigate to root/examples/scanner/user
you can double click those files and look at them, they should be ready to go.

There is a button at the top, a green one with an arrow in the middle, if you hover over it
the hint "make" will appear in the hint bar in the lower left. Click on it, the code should make
and when done a file called log.txt should pop up with no errors.


You have two built files; `firmware/0x00000.bin` and `firmware/0x40000.bin`. Those files should 
appear in root/firmare.

That's it! Move on to [[Uploading]] to a device.


## More Examples
More examples, like [Blinky](https://github.com/esp8266/source-code-examples/tree/master/blinky), can be found on GitHub, https://github.com/esp8266/source-code-examples.