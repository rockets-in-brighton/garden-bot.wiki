* Main requirement to reduce complexity of wiring and improve reliability is: +5V 1:8 and Gnd 1:2 (plus 2 x +5V/Gnd 2:2 cables for power/ground, and 2 x +5V 2:2 cables for Enable pins, and 2 x 1:1 cables for buttons)

* If it turns out that 4 of the +5V (the motor driver "Enable" pins) should have an in-line pull-up resistor:

  * Cap off 3 of the +5V pins for safety

  * Construct another cable 1:2+2 with inline resistor 10K-100K
