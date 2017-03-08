[Home](Home) / [References](References)

#I2C solution for Tx1 to RPLidar

The Tx1 does not support CP201x out of the box.  Recompiling the kernel module in order to add support for this to the Tx1 is proving to be challenging.  Efforts to connect to it using the UARTs  (1 & 2) have been unsuccessful.  I2C via an Arduino may be a viable alternative.

###Useful links
* [Jetson TX1 project to get another Lidar data via I2C](https://github.com/jetsonhacks/JHLidarLite_V2)
* [Jetson TX1 I2C tutorial](http://www.jetsonhacks.com/2015/12/08/gpioi2c-on-jetson-tx1-lidar-lite-v2-installation/)
* [Linux I2C reference](http://elinux.org/Interfacing_with_I2C_Devices)
* [Linux i2c Wiki](https://i2c.wiki.kernel.org/index.php/Main_Page)
* [I2C Device Library](https://www.i2cdevlib.com/)
* [SO article on setting the I2C rate to 400 khz in Linux](http://stackoverflow.com/questions/15337799/configure-linux-i2c-speed)

###Arduino
* [SLAMTEC's Arduino driver for RP Lidar A1](https://github.com/robopeak/rplidar_arduino)
* [Arduino Playground article on setting up I2C for 400 khz bandwidth](http://forum.arduino.cc/index.php?topic=16793.0)