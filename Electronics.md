## Baseline

This section outlines the initial set of actuators, sensors, and controller electronics chosen for the first iteration of the mecha-seal. While some research was done regarding available options for said components, the components listed below were chosen based on convenience rather than performance. Future iterations may require substitutions to the components listed below, and maybe even entirely new components altogether. However, this baseline should provide a good starting point for [development of the control software](Software#baseline).

### Actuators

The selection of actuators was more or less decided by my choice to reuse the drivetrain components from an old DYI robot kit. The drivetrain consists of two DC motors which independently deliver power to two wheels, each through a simple worm gear transmission.

[[images/motors_gears_wheels.jpg|height=600px]]

Unfortunately, we have very little information about the DC motors that were included with the kit, which means we're probably going to have to do some sort of characterization later on. For the time being, we'll focus on getting things to talk to each other before worrying about that.

### Sensors

The task that must be accomplished by the mecha-seal is basically that of balancing an inverted pendulum.

[[images/inverted_pendulum.png]]

At a high level, balancing an inverted pendulum requires that if the tilt angle is to the right of the vertical the base of the pendulum is moved towards the right, and if the tilt angle is to the left, the base is moved towards the left. A [simple tilt sensor](https://www.adafruit.com/product/173) may be sufficient to determine the direction of tilt, but with that information alone, it would be difficult to design a controller capable of balancing the inverted pendulum effectively since the controller would not know how far the pendulum is tilting and, in turn, how fast to move the base of the pendulum. Furthermore, if the pendulum was to swing sufficiently hard in one direction, a simple tilt sensor of the sort mentioned may give a false reading, likely causing the controller go unstable. Traditional cart and pole systems, as depicted in the image above, can make use of resolvers or encoders to measure the magnitude of the pole's tilt relative to the cart. Assuming the cart is on a surface of known, constant gradient this angle can be compared to the vertical to achieve stable control.

Unfortunately for us, the design of the mecha-seal does not incorporate any components with a fixed orientation with respect to the vertical. But fortunately, in recent years the cost of inertial measurement units (IMUs) capable of delivering rate and acceleration measurements, using both gyroscopes and accelerometers, has decreased to the point that they are a viable option. One [example from Adafruit](https://www.adafruit.com/product/1604) is capable of delivering measurements for 10 degrees of freedom (DOF)—3 axes accelerometer, 3 axes gyroscopic, 3 axes magnetic (compass), barometric pressure/altitude, and temperature—in a small, low-cost package.

[[images/adafruit/10dof_imu.jpg]]

The advantage of using an IMU with both gyroscopes and accelerators is that from its measurements we can derive not only which way is up and how far from up the robot is leaning but also the rate at which the robot's lean is changing. The ability to use rate feedback in our controller design will allow for better damping characteristics.

### Controller

Given that our chosen sensor is digital (or at least the interface is), the first controller we're going to tackle will be digital. Luckily Adafruit has developed an extensive collection of Arduino libraries to handle the low level communications for many of their sensors, including the 10-DOF IMU we'll be using. Therefore, it seems like a good idea to stick with the Arduino framework to take advantage of that. While Arduino boards would be a good place to start, a slew of other boards compatible with the Arduino toolchain are now available in the market, giving us plenty of options. Since the board needs to be carried on-board the robot, we would prefer one with a small form factor. However, it might be beneficial if we could write firmware that would work on both the chosen board and a good old-fashioned Arduino UNO, partly because I already have one available but also because there is a lot of documentation for Arduino boards out there which will come in handy for development. With those constraints in mind, a device like the [Adafruit Pro Trinket](https://www.adafruit.com/product/2000) might fit the bill (the board in the middle below).

[[images/adafruit/arduino_vs_trinkets.jpg]]

From the Adafruit website, the Pro Trinket features:

- An ATmega328
- 18 GPIO pins
- 2 extra analog inputs
- 28K of flash
- 2K of RAM
- Measures only 1.5" x 0.7" x 0.2"

The Pro Trinket (5V variant) uses the same Atmega328P chip as the Arduino UNO at the same speed and voltage, so most Arduino projects should work out of the box. Aside form the form factor, the main differences between the Pro Trinket and the Arduino UNO are as follows:

- Pins #2 and #7 are not available
- The on-board 5V regulator can only provide 150mA output
- Shields cannot be plugged directly into the Pro Trinket
- There is no Serial-to-USB chip onboard
- The bootloader on the Pro Trinket use 4KB of FLASH so the maximum firmware size is 28,672 bytes

None of which seem like serious limitations (especially when you consider that it costs less than half of what the Arduino UNO costs).