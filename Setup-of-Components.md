# Flash ESP32
## Requirements
The core template is written to be used with the Arduino IDE and needs to be flashed onto the ESP32 prior to use. Make sure the appropriate board manager is installed, up to date and select the board used.
Following libraries are needed:
* ArduinoJson by Benoit Blanchon
* Websockets by Markus Sattler
* Adafruit NeoPixel by Adafruit (needed for infoLED)
* ESP32Servo by Kevin Harrington (needed for servo motors)
* AccelStepper by Patrick Wasp (needed for stepper motors)
## Adjustments
Before the program can be flashed onto the ESP32 controller, the available hardware needs to be declared via the following options:
* **STEPPERCOUNT** _(number of steppers, maximum: 2)_
* **SERVOCOUNT** _(number of servos, maximum: 2)_
* **RELAISCOUNT** _(number of relais for example switching lasers, maximum: 2)_
* **ISCAMERA** _(set to true if hardware is an ESP32Cam)_
* **HASINFOLED** _(set to true if an info LED is installed)_

Except for the camera, additional information needs to be considered for other components:
* **Stepper Motor**
  * unipolar, 4 coils, half step mode
  * 4 pins need to be defined, 1 for each coil
  * pins are named from A to D
  * for 28BYJ-48 stepper: swap pins B and C
* **Servo Motor**
  * pin for control signal needs to be defined
  * other settings need to be set after flashing (see settings)
* **Relais**
  * pin for control signal needs to be defined
  * relais is open by default
  * relais opens if connection is lost
* **Info LED**
  * pin for control signal needs to be defined
  * number of LEDs need to be defined

Once the ESP is prepared, additional settings need to be configured. If the hardware configuration for the ESP is unknown it can be queried via the serial interface by passing the command `"identify"` _(note that the quotation marks are mandatory, the command will be ignored otherwise)_.

# Configure components
The ESPs are using _LittleFS_ to store their configuration in a settings.txt file. This file can be flashed onto the ESP with external tools or configured via the serial interface using the command `"serial setup"` _(note that the quotation marks are mandatory)_. If the serial setup is used, all neccessary settings will be polled via the serial interface. Setup routines only partially altering the settings or doing a complete setup can be chosen by entering a number:
* 0: complete setup
* 1: general information
* 2: stepper one
* 3: stepper two
* 4: servo one
* 5: servo two
* 6: relay one
* 7: relay two

After the setup is complete, the values will be stored and the ESP restarts with the new settings. The neccessary fields can be found in this section.
###  General information
The following fields can be configured for each ESP, they are vital for a normal function:
* **enterprise WiFi** -- boolean, set to true if an enterprise level WiFi is used (for example eduroam)
* **SSID** -- WiFi SSID to which the ESP should connect
* **username** -- only needed for enterprise WiFi, used for authentication
* **anonymous identity** -- only needed for enterprise WiFi, identity visible in the network
* **password** -- WiFi password to which the ESP should connect
* **socket IP** -- IP address of the socket server
* **socket Port** -- Port of the socket server
* **socket URL** -- URL of the socket server. standard: `/socket.io/?EIO=4`
* **component ID** -- unique identifier of the ESP. ESP will only act on events if this ID is included. Two ESPs can't have the same ID.
* **component Alias** -- alternative identifier of the ESP. ESP will listen to commands addressed to both ID and Alias and report its status seperately for each identifier. Use this option if two software components are combined in one hardware controler.
### Stepper Motor
each of the following fields needs to be configured for every available stepper:
* **control ID** -- name of the motor, ESP will identify the component by this. ID must be unique per ESP, even relais and servos must have different control IDs. Other ESPs can use identical control IDs for their components, though.
* **accelleration** -- accelleration of the stepper in steps/s²
* **speed** -- maximum speed of the stepper in steps/s
* **current position** -- current position of the stepper. ESP will keep track of the steps but store them only if a proper restart is issued
* **minimum position** -- lower bound of the stepper range. ESP will not allow the motor to be driven further than this
* **maximum position** -- upper bound of the stepper range. ESP will not allow the motor to be driven further than this
* **initialization** -- number of steps to drive upon booting. Use to drive motor against hardware or switches to initialize position. Current position will be set to minimum position if <0 or to maximum position if >0.
* **slider** -- boolean, switches control to relative values ranging from 0 to 100 if true
### Servo Motor
each of the following fields needs to be configured for every available servo:
* **control ID** -- name of the motor, ESP will identify the component by this. ID must be unique per ESP, even relais and stepper must have different control IDs. Other ESPs can use identical control IDs for their components, though.
* **frequency** -- frequency of the control signal in Hz. Standard is 50 Hz.
* **minimum duty** -- minimum duty time of the control signal in µs. Standard is 1000 µs.
* **maximum duty** -- maximum duty time of the control signal in µs. Standard is 2000 µs.
* **servo minimum** -- minimum integer, to which the control parameter should be mapped to. Standard is 0 degree.
* **servo maximum** -- maximum integer, to which the control parameter should be mapped to. Standards are 90 and 180 degree.
* **initilization** -- integer between servo minimum and servo maximum that the servo will be set to on start up.
* **relative control** -- boolean, switches control from relative movement (true) to absolute angle values (false).
### Relay
the following field needs to be configured for every available relais:
* **control ID** -- name of the relais, ESP will identify the component by this. ID must be unique per ESP, even stepper and servos must have different control IDs. Other ESPs can use identical control IDs for their components, though.