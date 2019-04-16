Per the development plan, the Test Suite contains utility apps for standalone operation/testing of automated equipment. The Keysight application (Sensit.App.Keysight) is one of these apps, and is designed to interface with the [Keysight 34972A Datalogger](https://www.keysight.com/en/pd-1756491-pn-34972A/lxi-data-acquisition-data-logger-switch-unit).

# User Manual

## Hardware
The 34972A datalogger uses a USB VISA connection to communicate, so the only hardware needed (besides the datalogger itself) is a USB A to B cable.

## Connecting
After starting the app, the VISA Devices section will auto-populate with known VISA device identifiers available on your PC.  Select one, then click the **Open** radio button.  The app will attempt to communicate with the datalogger, and will show an error if the device is not present or does not respond.  If connection is successful, the word "Sensit" should be displayed on the datalogger.  Clicking the **Close** button will close the VISA connection.

## Configuration
The datalogger supports data acquisition cards with multiple banks, and each bank can have many channels, each of which will provide data.  Select the desired **Bank** and **Number of Channels** to read from, then click **Configure** to send the settings to the instrument.  The app will use contiguous channels beginning with channel 0 (although the underlying driver in the SDK supports using any combination of channels within a bank).  Then click **Measure** to take a single reading from each configured channel in the datalogger.

## Data
Every time a measurement is taken, a new set of measurements from each configured channel will be populated in the Data section at the bottom of the app.

## Closing the App
Use the **File --> Close** menu item or the app's close button to close the VISA connection (if it is still open) and exit the application.