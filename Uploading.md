To upload to the module, configure the following pins:

|  Pin   | Level | Description 
| ------ | ----- | -----------
| CH_PD  | High  | Enables the chip
| GPIO0  | Low   | Selects UART download [[boot mode|Boot-Process#esp-boot-modes]]
| GPIO2  | High  | Selects UART download [[boot mode|Boot-Process#esp-boot-modes]]
| GPIO15 | Low   | If availble. Selects UART download [[boot mode|Boot-Process#esp-boot-modes]]

Pinout is in [[Hardware versions|Hardware_versions]]

If you are using the Donnware ESP8266 board, just plug the FTDI programming dongle in and the above is taken care of for you.

## Uploading the Scanner Example
```
From the Codeditor, click on the Project menu and click on the item espTerminal.
The ESPflashy terminal program will open, click on the tab "Table" use
the panel to the right to navigate to the location of your firmware files,
root/examples/scanner/firmware, drag and drop the file to the table on the left,
under file name, the address part is automatically populated for you from 
the file name. Do this for both files.

Click the check box next to each one. Now, any items checked will be uploaded, so make sure to only
check the ones you want. Using this system you can keep multiple versions and different 
projects in the table for upload and switch between them easily.

Then just click on the button "Flash Selected" and the esp terminal program
will start toggling GPIO2 a second and do the uploads automatically.

When it is done, just click on the tab labeled "Terminal" and then uncheck both GPIO0
and CH_PD, your device should boot right up.

## Caveats
- Note to Windows users: For the port argument, use standard port names, e.g. `COM3`,
you will need to look for the right COM port for the FTDI dongle you just plugged in,
it will probably be a higher up number.
- The reason it is left in reset mode after the flashing is done, is so you can flip over to 
the terminal and release it from reset mode when you are ready rather than doing all that 
automatically.

