## Getting the ball rolling

The basic design of the mecha-seal was inspired by a DIY robot kit my parents got me as a chlid. While not capable of blancing on its two wheels, this little robot displayed four basic behaviours: random movement with collision avoidance, photovore (light seeking), photophobe (light avoiding), and right-hand-rule maze solving.

[[images/kit_details.jpg]]

In fact, I was able to find it in a box of old things and it seemed like scavenging some components from it was a good place to start. The built-in PIC12C505 microcontroller came pre-programmed with the aforementioned behaviours, and the PCB included a 24 pin DIP socket and serial programming cable connector to allow for upgrades using a [BASIC Stamp 2 module](https://www.digikey.com/products/en?mpart=BS2-IC&v=149). However, given that the price of microcontroller boards has decreased significantly over the past few years thanks to platforms like Arduino, it seemed best not to waste too much time figuring out how to interface with the electronics, and I decided to re-use only the motors, gears, and wheels.

[[images/motors_gears_wheels.jpg]]