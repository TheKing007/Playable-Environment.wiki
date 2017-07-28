## About Command
It contains the basic operations to do with digital ports. You have to set a valid MIN_DIGITAL_PORT and MAX_DIGITAL_PORT values before. [See how to declare globals](https://github.com/TheKing007/Playable-Environment/wiki/SetGlobal).

## Available Sub Commands
### PINMODE
Set a terminal as **INPUT** or **OUTPUT**. 
### Sintax
`DIGITAL <PINMODE <port_number> <[INPUT|OUTPUT]>>`
### Examples
* DIGITAL PINMODE 22 INPUT
* DIGITAL PINMODE 53 OUTPUT
### String return
This command does not return any data.
***
### SET 
Changes the **HIGH** or **LOW** value of a specific digital terminal.
### Sintax
`DIGITAL <SET <port_number> <[HIGH|LOW]>>`
### Examples
* DIGITAL SET 22 HIGH
* DIGITAL SET 53 LOW
### String return
This command does not return any data.
***
### GET
Obtains the **HIGH** or **LOW** value of a specific digital terminal.
### Sintax
`DIGITAL <GET <port_number>>`
### Examples
* DIGITAL GET 22.
* DIGITAL GET 53.
### String return
* **HIGH** when the terminal has 1 logic.
* **LOW** when the terminal has 0 logic.
***
### GETALL
Obtains the **HIGH** or **LOW** value of all digital terminals.
### Sintax
`DIGITAL <GETALL>`
### Examples
* DIGITAL GETALL.
### String return
* String in format *<name_terminal_1>,<value_terminal_1>|<name_terminal_2>,<value_terminal_2>| ... <name_terminal_n>,<value_terminal_n>*.
* If MIN_DIGITAL_PORT is set as 22 and MAX_DIGITAL_PORT is set as 25 it will returns D22,(1 or 0)|D23,(1 or 0)|D24,(1 or 0)|D25,(1 or 0).
* It does not matter the pinmode terminal values. You will get the current port state regardless if it has been declared as INPUT or OUTPUT.
# Next Step
[Analogic Values](https://github.com/TheKing007/Playable-Environment/wiki/Analog)
