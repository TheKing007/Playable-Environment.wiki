# Testing Via Serial
You can connect via [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) and send Arduino commands directly. Of course, the sent commands can not be only from Unity 3D, it can be sent by Python or other language compatible with SerialPort.

The Arduino firmware gets data like SQL, via serial to be communicated in a easier way. We will use Putty to **teach you how our Arduino sketch works**.

# Loading Sketch
In first place you have to mount the Arduino sketch located on "firm\Console\" path. Compile it and upload them into Arduino MEGA. See this in [Arduino Official Site](https://www.arduino.cc/en/Guide/Windows)

# Setting Up Putty
The Arduino serial port is usually COM3, but if your computer has been chosen other you can change it easily.

## Session Category
* Change "Connection type" to "Serial" value.
* Set Serial line to "COM3".

[See how it must be.](https://drive.google.com/open?id=0BzmTv269mfaRR3VBN08zQXhad1U)

## Terminal Category
* Set "Local echo" and "Local line editing" property to "Force on" value of "Line discipline tools" section.

[See how it must be.](https://drive.google.com/open?id=0BzmTv269mfaRVm9Mc283SzBCTUU)

## Session Category
* Set a current session name and save it to be used in a near future.

[See how it must be.](https://drive.google.com/open?id=0BzmTv269mfaRMHVkUTFqNjdmcEU)

# Next Step
Starting [SetGlobal](https://github.com/TheKing007/Playable-Environment/wiki/SetGlobal).
