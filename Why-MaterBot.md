[Home](Home) / [References](References)

# Why MaterBot?

### Purpose

WPILib provides a base robot framework, however this framework is very basic. The purpose of this project is to built upon the foundation provided by WPILib and add additional features that can be used from season to season.

Typically, the Robot class is derived from the IterativeRobot class. Using Java's inheritance and encapsulation capabilities, MDRobotBase interjects a class in the middle of the hierarchy to add new features and improve other features.

![MDRobotBase Class Hierarchy](https://github.com/MDHSRobotics/TeamWiki/blob/master/diagrams/MaterBot%20Class%20Hierarchy.png)

Features

* __Improved Configuration__ which facilicates the composition and configration of a robot and includes the use of the Preferences Framework to persist setting changes
* __MDConsole Support__ which enables the use of MD console to configure robot settings and observe robot events, sensor readings, and log messages
* __Improved Logging__ which faclilitates debugging and supports the ability to send log messages to the MDConsole
* __Core Subsystem__ which provides the ability to set certain core robot settings via the configruation framework
* __WebSockets Subsystem__ which provides the ability to stream data to the MDConsole
* __Diagnostics Subsystem__ which periodically scans sensor readings and sends them to the console for display or recording
* __Drive Sybsystem__ with the ability to select tank, mecanum, or 4 wheel drive via configuration settings and the ability to tune drive settings via the console
* __ADIS16448_IMU Gyro Implementation__ so that this gyro can easily be added on any robot
* __I2C Arduino Extension__ which allows us to add Artuino devices, sensors and actuators as extensions to our RoboRio robot
