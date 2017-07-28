## About Command
It sets the specific global variable.

## Available Globals
* **MIN_DIGITAL_PORT**. The minimum digital port number.
* **MAX_DIGITAL_PORT**. The maximum digital port number.
* **MIN_ANALOG_PORT**. The minimum analog port number.
* **MAX_ANALOG_PORT**. The maximum analog port number.
* **MIN_PWM_PORT**. The minimum PWM port number.
* **MAX_PWM_PORT**. The maximum PWM port number.

## Example
If you want to set up the **Arduino MEGA 2560** configuration, you may write the commands below. Every line is an intro key.

* SETGLOBALS MIN_DIGITAL_PORT 22
* SETGLOBALS MAX_DIGITAL_PORT 53
* SETGLOBALS MIN_ANALOG_PORT 0
* SETGLOBALS MAX_ANALOG_PORT 15
* SETGLOBALS MIN_PWM_PORT 2
* SETGLOBALS MAX_PWM_PORT 13