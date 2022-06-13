Welcome to the Mk-I wiki!

Mk-I is a quadruped robot designed by myself from scratch using:

- 12 SG90 Towerpro Servo motors.
- 3D printed parts (body & legs)
- [Adafruit 16-Channel 12-bit PWM/Servo Driver - I2C interface](https://core-electronics.com.au/adafruit-16-channel-12-bit-pwm-servo-driver-i2c-interface-pca9685.html?gclid=CjwKCAjwnZaVBhA6EiwAVVyv9Cak4lyKPAXJWWnhoUid1b5bu6g6MtxUvG9zQ_uWLq5cSZg_tJoziBoCTA8QAvD_BwE)
- Raspberry Pi 3B+
- Variable power supply supplying 6V / 30A

The code is written in Python and there is a configuration utility that helps to configure the leg positions.

The legs make use of the servo horns that come with them. The horn is inserted into each leg frame to provide direct-drive movement.

There are three servos per leg - two in the shoulder proving three axes of movement and one in the knee allowing the foreleg/foot to move in two dimensions.

The body of Mk I is printed in three parts - the frame, which holds the servos, the Servo Driver and ultimately the Raspberry Pi 3B+

![Mk I](https://github.com/ChrisCarrAu/mk-i/blob/master/video/MkI.mkv)