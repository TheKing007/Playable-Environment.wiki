## About Command
It contains the basic operations to do with analogic ports. You have to set a valid MIN_ANALOG_PORT and MAX_ANALOG_PORT values before. [See how to declare globals](https://github.com/TheKing007/Playable-Environment/wiki/SetGlobals).

## Available Sub Commands
### GET
Obtains the value of a specific analog terminal.
### Sintax
`ANALOG <GET <port_number>>`
### Examples
* ANALOG GET 22.
* ANALOG GET 53.
### String return
* A integer value between 0 and 1023.
### GETALL
Obtains values of all analogic terminals.
### Sintax
`ANALOG <GETALL>`
### Examples
* ANALOG GETALL.
### String return
* String in format *<name_terminal_1>,<value_terminal_1>|<name_terminal_2>,<value_terminal_2>| ... <name_terminal_n>,<value_terminal_n>*.
* If MIN_ANALOG_PORT is set as 0 and MAX_ANALOG_PORT is set as 3 it will returns D0,(0 >= value <= 1023)|D1,(0 >= value <= 1023)|D2,(0 >= value <= 1023)|D3,(0 >= value <= 1023).
* It does not matter the pinmode terminal values. You will get the current port state regardless if it has been declared as INPUT or OUTPUT.
