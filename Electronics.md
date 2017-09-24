## Actuators

This was more or less decided by my desire to reuse the drivetrain components from an old DYI robot kit. The drivetrain consists of two DC motors which independently deliver power to two wheels, each through a simple worm gear transmission.

[[images/motors_gears_wheels.jpg|height=600px]]

## Sensors

The task that must be accomplished by the mecha-seal is basically that of balancing an inverted pendulum.

[[images/inverted_pendulum.png]]

At a high level, balancing an inverted pendulum requires that if the tilt angle is to the right of the vertical the base of the pendulum is moved towards the right, and if the tilt angle is to the left, the base is moved towards the left. A [simple tilt sensor](https://www.adafruit.com/product/173) may be sufficient to determine the direction of tilt, but with that information alone, it would be difficult to design a controller capable of balancing the inverted pendulum effectively since the controller would not know how far the pendulum is tilting and, in turn, how fast to move the base of the pendulum. Furthermore, if the pendulum was to swing sufficiently hard in one direction, a simple tilt sensor of the sort mentioned may give a false reading, likely causing the controller go unstable. Traditional cart and pole systems, as depicted in the image above, can make use of resolvers or encoders to measure the magnitude of the pole's tilt relative to the cart. Assuming the cart is on a surface of known, constant gradient this angle can be compared to the vertical to achieve stable control.

Unfortunately for us, the design of the mecha-seal does not incorporate any components with a fixed orientation with respect to the vertical. But fortunately, in recent years the cost of inertial measurement units (IMUs) capable of delivering rate and acceleration measurements, using both gyroscopes and accelerometers, has decreased to the point that they are a viable option. One [example from Adafruit](https://www.adafruit.com/product/1604) is capable of delivering measurements for 10 degrees of freedom (3 axes accelerometer, 3 axes gyroscopic, 3 axes magnetic (compass), barometric pressure/altitude, and temperature) in a small, low-cost package.

[[images/adafruit/10dof_imu.jpg]]

The advantage of using an IMU with both gyroscopes and accelerators is that from its measurements we can derive not only which way is up and how far from up the robot is leaning but also the rate at which the robot's lean is changing. The ability to use rate feedback in our controller design will allow for better damping characteristics.

## Controller