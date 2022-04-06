The Datalogger application (Sensit.App.Log) is designed to log data from devices that can be polled via a serial port.  Note:  A new release with more features (more port settings, ability to stop automatically) is in the works, so the current installer doesn't match the source code!

# User Manual

## Requirements
A serial port is required.  That's all.  The device you're communicating with must support some sort of text-based command, to which it issues a response.  [SCPI](https://en.wikipedia.org/wiki/Standard_Commands_for_Programmable_Instruments) instruments work well.  So do Arduinos if you program them to print a sensor reading after receiving a character.

## Filename
Click the browse button to select a file name/location.  When running, the app will create a CSV file with separate entries for each response of the serial device.  All entries are timestamped.

## Serial Port
Select the serial port, baud rate, and number of stop bits to match the device you wish to communicate with.  A refresh button (which looks like two blue arrows) will repopulate the available serial ports.  Then click the "Open" radio button to open the port with the selected settings.

## Sample Interval
The sample interval sets how often the app will poll the serial device.  If using with the Automate app, set this to 500 ms.  If both apps are set to 1000 ms (the default rate that Automate records data), then rounding errors will cause some data to not have matching timestamps between Automate and Datalogger.  Setting Datalogger to poll at 500 ms ensures that there will always be a data point that matches each datum collected by the Automate app.

## Stop
(Not yet implemented!)  Various settings for when to stop logging.

## Command
Whatever is typed in this text box will be sent over the serial port, with the frequency selected by the _Sample Interval_ above.  The text may include "\n" for a newline character, or "\r" for a carriage return.  The command is saved between sessions of the app.

## Response
Every time the app polls the serial port, whatever response it gets is printed in this text box.  This allows you to check that the device is working as expected and preview data.

## Start/Stop
Pretty self-explanatory.  Click _Start_ to begin logging data from the serial device, and _Stop_ to quit logging.

## Closing the App
Use the **File --> Close** menu item or the app's close button to close the serial port (if it is still open) and exit the application.