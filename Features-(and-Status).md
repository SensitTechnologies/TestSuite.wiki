Features necessary for the first iteration are highlighted in bold.
* Interface to a variety of test equipment.
  * [x] Prompt an operator for manual control.
  * [x] **Cole-Parmer Mass Flow Controller**
  * [x] **2nd Mass Flow Controller (enables gas concentration control)**
  * [x] **Keysight datalogger**
  * [ ] Dwyer 16B Temperature Controller
* Interface to a variety of devices under test.
  * [x] Device Under Test Simulator
  * [x] **Analog sensor**
* Support a variety of communication protocols.
  * [x] **VISA.IVI**
  * [x] **SCPI**
  * [x] **Serial port**
  * [ ] MODBUS
* Provide a Graphic User Interface.
  * [x] **Present an *overview* where user can set options, run tests, see DUT status**
  * [ ] View *status* while testing, showing controlled and independent variables from test equipment
  * [ ] View data gathered from each *DUT* (via embedded Excel or simple data grid)
* Record test data for further analysis.
  * [x] **CSV**
  * [x] Excel
  * [ ] SQL or Mongo Database
* Provide a calculation library to generate test results.
  * [x] Convert units of measure.
  * [x] Linearize calibration data.
* Store settings in serializable classes.
  * [x] System settings
  * [x] DUT information (model, range, available tests).
  * [x] Test information (variables, setpoints).
  * [ ] Provide a GUI to edit settings.