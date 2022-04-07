The Programmer application (Sensit.App.Programmer) is our first attempt at a custom production fixture.  It's super customized for a specific application, so is not likely to be useful outside of Sensit's production environment.  We plan to replace it with a more general-purpose app later.  It gathers data from a device's serial number, and sends text-based commands to a firmware-based fixture that programs an EEPROM based on the serial number.  The GUI gives a simple red/green light to the operator when the test finishes.

# User Manual

## Requirements
A serial port is required, along with a custom device that accepts the text-based commands that are currently hard-coded into the app.  Hopefully you're just playing with the project's code, because there's no way this app will be useful to you otherwise.

## Barcode
Type a serial number into this text box, then press ENTER.  Or use a barcode scanner.  Make sure you configure the barcode scanner to send a newline after the text.

## Status
Our application fixture has four places, and so there are four buttons that correspond to the devices under test.  They turn red or green after being tested.  Red if something goes wrong.  Green if the test passes.

## Closing the App
Use the **File --> Close** menu item or the app's close button to close the serial port (if it is still open) and exit the application.