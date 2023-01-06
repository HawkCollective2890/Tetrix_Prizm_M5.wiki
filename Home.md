# Logic behind this project:<p>
[Pitsco](https://www.pitsco.com/) sells a $109 box to allow [Tele-op](https://www.pitsco.com/TETRIX-Tele-Op-Control-Module) that works with a Works with a PS4 controller( not included ) . They want $109 (@ the time of writing) for what is essentially $5 in electronics and a really nice package & code that interfaces perfectly with the Prizm module.  

Since the Prizm connects via i2c, I thought I could add the [M5 Atom Matrix ](https://shop.m5stack.com/products/atom-matrix-esp32-development-kit) ($12) to be an I2C receiver (formerly slave) device add the PS4 library and be done.  Through research I discovered that the ESP32 I2C receiver is broken. So I gave up.

Then it came to me. There are three (3) Atmega chips in the Prizm. A Transmitter ( Master ) and 2 receivers. I do not have easy access to the receivers, but I do to the transmitter. I could write some code that would turn the existing transmitter into a receiver and have the M5 act as the new transmitter. It could also gain a display, WIFI (OTA updates?), accelerometer, and a few ports.This could also work with the M5 Atom Light($8), M5Stick family($15), or the M5 Stack($40-55). In reality, it could work with any ESP32 device, but I like the packaging on the M5 family. I have never attempted this level of hackery before, but hey, it's for my students so why not try!

After disabling the watchdog feature ( no ESP32 equivalents), and slightly modifying the code to allow for Wire (I2C) for ESP32 it just worked, mostly. I had full control of the other 2 receiver chips and all their commands, Servos, and motor controllers, but not the bits attached to the old transmitter directly.

I set out to write code for the former transmitter that will make it a receiver and regain access to the ports directly connected to it
* Battery voltage
* Grove connectors D2(&D9),D3,D4,D5,A1,A2,A3,I2C
* Green start button
* Green LED
* Red LED

In writing this, I realized that I could add other Arduinos to the I2C bus, load the new receiver code on it, and turn it into a port extender. Allowing for more ports if needed. BONUS!!!