[Home](Home) / [References](References) / [Understanding MaterBot](Understanding MaterBot)

#How to Configure the Robot?

The robot is initially configured in the Java code.  One of the improvements over the out of the box framework has been the simplification of the steps needed to configure the robot.  All robot configuration is done in only 2 places:
* __Robot.java__  - this is used to configure subsystems, settings, sensor readings and commands
* __OI.java__ - this is used to configure the OI, like mapping commands to joystick buttons

The Robot.java file is where one configures the commands, subsystems, actuators and sensors of the robot. The configuration code is put in the __configureRobot()__ method.  There are a few global settings that are also configured in this method.

The OI.java file is where one configures operator interface related items, like what command is triggered when a button is pressed an in what direction a robot moves when one of the joysticks is moved in a particular manner.  The configuration code is put in the _configureOI()_ method.  

####Global Settings
A few global robot settings can be configured.  They are:
* __WebSocket__: You can choose to turn WebSockets `on` or `off`.  WebSockets streaming is one of improvements added to the base robot.  This is the infrastructure that enables both the MD Console and the ability to record telemetry information to the NoSQL database for review and analysis.

   * To enable WebSockets: 
   ```java
   enableWebSockets();
   ```

   * To disable WebSockets:
   ```java
   disableWebSockets();
   ```
 

####Drive Subsystem
The Drive subsystem is a special subsystem in that there is code in the framework specifically geared to facilitating drive system functions.  To configure a drive system, add and configure an instance of MDDriveSystem to Robot class.  Note the structure below.  The MDDriveSystem constructor is used to specify a name to the subsystem and indicate the type of drive system is desired. Motors and sensors are added by calling the appropriate add method from the MDDriveSystem class.  __Important__ The configuration of a subsystem is finalized by calling the configure() method of the MDDriveSystem class.  Below is an example of a configuration for a drive system:
```java
add(new MDDriveSubsystem(this, "driveSystem", Type.TankDrive)
  .add(MotorPosition.left, new Victor(0))
  .add(MotorPosition.right, new Victor(1))
  .add("distanceSensor",new MDAnalogInput(0))
  .add("accelerometer", new MD_BuiltInAccelerometer())
  .configure()
);	
```

####Subsystem
Configuring a subsystem is a 2 step process.

1. Create a class that extends MDSubsystem

   Below is an example of a creating a subsystem class.  In our example, a canon subsystem will be added to a robot.    
   ```java
    public class CanonSubsystem extends MDSubSystem{
        ...
    }
   ```

2. Configure robot to include the subsystem

   Below is an example of a configuration for a subsystem.  In our example, a canon subsystem has a tile motor, an encoder to detect the angular position of the canon, a shooting motor, and a contact switch to see if the canon is loaded
   ```java
add(
  new CanonSubsystem(this,"canon")
    .add("tiltMotor", new Victor(3))
    .add("shootMotor", new Victor(4))
    .add("loadSolenoid",new Solenoid(0))
    .add("tiltEncoder", new MDAnalogInput(2))
    .add("isLoadedSwitch", new MDDigitalInput(2))
    .add("shootSpeed",new DoubleConfigSetting(0.0, 1.0, 0.87))
    .configure()
);	
   ```

####Example Robot Configuration
Below is an example of a Robot class that extends MDRobotBase and demonstrates the configuration of the robot:

* Robot.java
   ```java
   public class Robot extends MDRobotBase{
      public void configureRobot(){
        //enable WebSockets to support MDConsole and event streaming to database
        enableWebSockets();

        //add the drive subsystem
	add(new MDDriveSubsystem(this, "driveSystem", Type.TankDrive)
	  .add(MotorPosition.left, new Victor(0))
	  .add(MotorPosition.right, new Victor(1))
	  .add("distanceSensor",new MDAnalogInput(0))
	  .add("accelerometer", new MD_BuiltInAccelerometer())
	  .configure()
	);	

        //add subsystem

	add(
	  new CanonSubsystem(this,"canon")
	  .add("tiltMotor", new Victor(3))
	  .add("shootMotor", new Victor(4))
	  .add("loadSolenoid",new Solenoid(0))
	  .add("tiltEncoder", new MDAnalogInput(2))
	  .add("isLoadedSwitch", new MDDigitalInput(2))
	  .add("shootSpeed",new DoubleConfigSetting(0.0, 1.0, 0.87))
	  .configure()
        );	         
      }
   }
   ```

* OI.java

   ```java
   ```