Welcome to the Sensit TestSuite wiki!  Here you will find a user manual for each application within the suite, as well as design notes about how the source code is organized.

## Development Plan
The software suite is organized into several projects:
* A Software Development Kit (SDK) which contains utilities for each of the
 deliverables and can be reused in future applications.
* A Calibration app which utilizes the SDK to perform automated tests.
* Utility apps for standalone operation/testing of automated equipment.
* A collection of unit-tests for the SDK to aid development and maintenance.

This project's core features are in active development.  After the initial
application is delivered, support for more general testing/calibration, and
more types of test equipment will be added to the SDK as needed.  As automation
tools are added to the SDK, those tools may also be used to streamline
production of manufactured products.

The project is organized to facilitate rapid testing of the project itself.
* Whenever possible, each class is to have its own unit test.
* Each piece of automated test equipment is to have its own GUI project which
  can test its performance.
* Within the calibration app, a "simulator" can be chosen as the device under
  test, and any controlled or independent variable, rather than being gathered
  from a physical piece of equipment, can be provided by setting a "manual" test
  equipment option.  This allows any test to be run with any combination of
  virtual or real equipment and data.