## Baseline

### Motor control

Getting the DC motors to move at various speeds should be relatively straightforward thanks to [this tutorial from Adafruit](https://learn.adafruit.com/adafruit-arduino-lesson-13-dc-motors/). Following the tutorial will get us most of the way there, but, because we are using an Adafruit Pro Trinket, we will need an additional power supply for the motor.

[[images/diagrams/dc_motor_control.jpg|height=600px]]

This is the circuit as implemented:

[[images/dc_motor_control.jpg|height=600px]]

And this is the firmware source:

```cpp
/*
Adafruit Arduino - Lesson 13. DC Motor
*/
#include <Arduino.h>


int motorPin = 3;

void setup()
{
  pinMode(motorPin, OUTPUT);
  Serial.begin(9600);
  while (! Serial);
  Serial.println("Speed 0 to 255");
}


void loop()
{
  if (Serial.available())
  {
    int speed = Serial.parseInt();

    Serial.println(speed);

    if (speed >= 0 && speed <= 255)
    {
      analogWrite(motorPin, speed);
    }
  }
}
```

### Sensor processing

### Control algorithms