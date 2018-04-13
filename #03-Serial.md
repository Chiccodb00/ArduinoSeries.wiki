# Serial
## Description
In this third episode of the Arduino series, I talked about serial communication.

It allows a very simple way to comunicate via the serial protocol to other devices connected to him, or via USB cable or directly through the RX and TX pins.

You can find the schematics of this example in the .fzz file (use Fritzing to open).

## What the sketch actually do

It controls the led via some serial commands:

`ON      -> Turn Led ON`

`OFF     -> Turn Led OFF`

`DISABLE -> Disable serial`

It also returns `CLICK` when the button is pressed (using interrupts)