Welcome to the Sensit TestSuite wiki!  Here you will find a user manual for each application within the suite, as well as design notes about how the source code is organized.

## Development Plan
The software suite is developed in C# using Visual Studio.  Sensit is familiar with these technologies and can easily support them.  If needed, a future project could upgrade these applications to run on a variety of platforms, including Android, Linux, or as web applications.

The software suite is organized into several projects:
* A **Software Development Kit** (SDK) which contains reusable modules.
* The **Automated Test App** which utilizes the SDK to perform automated tests.
* **Utility apps** for standalone operation/testing of automated equipment.
* A collection of unit-tests for the SDK to aid development and maintenance.  (Some are there...others are missing.)

This project is designed to be expandable with support for more test equipment as needed.  Add a class for a new piece of equipment, and it will be imported into the Automated Test App during the next build.

The project is organized to facilitate rapid testing of the project itself.
* Whenever possible, each class is to have its own unit test (ok...that part is still in progress).
* Each piece of supported test equipment is to have its own GUI project which can test its performance.
* Within the Automated Test App, a "simulator" can be chosen as the device under test which will provide dummy data, and any variable, rather than being gathered from a physical piece of equipment, can be provided by setting a "manual" test equipment option.  This allows any test to be run with any combination of virtual or real equipment and data.

## Features
* Interface to a variety of devices/equipment.
  * [x] "manual" device (which prompts operator to enter values)
  * [x] "simulator" (which makes up dummy values)
  * [x] Generic serial device (send a message, get a response)
  * [x] [Mass Flow Controller](https://www.coleparmer.com/p/masterflex-mass-flowmeter-controllers-for-gas/43456)
  * [x] [DC Power Supply](https://www.gwinstek.com/en-global/products/detail/GPD-Series)
  * [ ] Temperature Controller/Chamber
  * [ ] [KTA-223](https://oceancontrols.com.au/KTA-223.html) and [KTA-223](https://oceancontrols.com.au/KTA-225.html) Arduino-based DAC
* Support a variety of communication protocols.
  * [x] Serial port
  * [x] SCPI
  * [ ] MODBUS
* Record test data for further analysis.
  * [x] CSV
  * [ ] Database