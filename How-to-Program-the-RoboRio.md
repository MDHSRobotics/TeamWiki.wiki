[Home](Home) / [Tutorials](Tutorials)

# How to Program the RoboRio

## Set up Development Environment
In order to be able to program a RoboRio, you need a development workstation with appropriate tools.  We are currently using Java as the programming language for the robot.  Tools you will need are listed in the FRC documentation.
* [FRC Java Programming](https://wpilib.screenstepslive.com/s/4485/m/13809)

## Java basics
Check out the information on the FRC Java Programming page.  They provide good information on Java Basics, understanding the Robot base class and how to get started.
* [FRC Java Programming](https://wpilib.screenstepslive.com/s/4485/m/13809)

## Create Season Specific Project
Each season will require a unique fit to purpose robot.  A project must be created for each season.  Instead of starting from scratch, a base project, [MaterBot](https://github.com/MDHSRobotics/MaterBot), was created that encapsulate common tasks, adds additional features and improves configuration and logging.  
*  fork [MaterBot](https://github.com/MDHSRobotics/MaterBot), see the [How to Fork MaterBot](How to Fork MaterBot) tutorial for instructions.

## Design Robot Subsystems
First, review [Control System Contepts](Control System Contepts).
A robot will have a number of actuators, motors and sensors needed to achieve the objectives of the mission.  These are organized in subsystems.  A robot typically has 1 drive subsystem.  A robot can have additional subsystems based on robot needs.  For example, a robot could have an arm subsystem and lift subsystem.  For each subsystem, determine the following:
* motors needed by the subsystem
* actuators, e.g. pneumatic linear actuator, needed by the subsystem
* sensors, e.g. contact switches, distance sensors, etc., used by the subsystem

Create a document in the project created for the robot detailing the subsystems needed for the robot.

####Drive Subsystem
The drive subsystem is a special subsystem.  There is special code in the framework specific to the drive subsystem.  The framework supports 3 types of drive systems:
* _Tank Drive_: A tank drive, as the name implies, is a drive system where the robot is powered by two drive trains, a left drive train and a right drive train.  Each drive train could be powered by one or more motors, however, when more than one motor is used, the motors are linked together in a geared assembly and must synchronized.  There could be tank threads connecting wheels on one side or a belt can also be used to link wheels on one side.  
* _Four Wheel Drive_: A four wheel drive is a drive system where each of the four wheels are independently powered by a separate motor.  
* _Mecanum_: A mecanum drive system is a variant of the four wheel drive system where mecanum wheels are used.  This type of drive system allows lateral movement of a robot without having to turn the robot.

Other drive systems are possible but will require custom development.

Determine the type of drive system your robot will require, include that in the subsystem design document.

## Configure Robot
The robot is configured by the code.  One of the improvements over the out of the box framework has been the simplification of the steps needed to configure the robot.  All robot configuration is done 2 places:
* __Robot.java__ 
* __OI.java__

The Robot.java file is where one configures the commands, subsystems, actuators and sensors of the robot. The configuration code is put in the _configureRobot()_ method.  There are a few global settings that are also configured in this method.

The OI.java file is where one configures operator interface related items, like what command is triggered when a button is pressed an in what direction a robot moves when one of the joysticks is moved in a particular manner.  The configuration code is put in the _configureOI()_ method.  

####Global Settings
A few global robot settings can be configured.  They are:
* __WebSocket__: You can choose to turn WebSockets `on` or `off`.  WebSockets streaming is one of improvements added to the base robot.  This is the infrastructure that enables both the MD Console and the ability to record telemetry information to the NoSQL database for review and analysis.

   * To enable WebSockets 

   `enableWebSockets();`

   * To disable WebSockets 

   `disableWebSockets();`
    

####Drive Subsystem
The Drive subsystem is a special subsystem in that there is code in the framework specifically geared to facilitating drive system functions.  To configure a drive system, add and configure an instance of MDDriveSystem to Robot class.  Note the structure below.  The MDDriveSystem constructor is used to specify a name to the subsystem and indicate the type of drive system is desired. Motors and sensors are added by calling the appropriate add method from the MDDriveSystem class.  __Important__ The configuration is finalized by calling the configure() method of the MDDriveSystem class.  Below is an example of a configuration for a drive system:

		add(new MDDriveSubsystem(this, "driveSystem", Type.TankDrive)
				.add(MotorPosition.left, new Victor(0))
				.add(MotorPosition.right, new Victor(1))
				.add("distanceSensor",new MDAnalogInput(0))
				.add("accelerometer", new MD_BuiltInAccelerometer())
				.configure()
		);	

####Subsystem
Configuring a subsystem is a 2 step process.
1. Create a class that extends MDSubsystem
Below is an example of a creating a subsystem class.  In our example, a canon subsystem will be added to a robot.   
    public class CanonSubsystem extends MDSubSystem{
        ...
    }
2. Configure robot to include the subsystem
Below is an example of a configuration for a subsystem.  In our example, a canon subsystem has a tile motor, an encoder to detect the angular position of the canon, a shooting motor, and a contact switch to see if the canon is loaded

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

####Example Robot Configuration

    public class Robot extends MDRobotBase{

        ...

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

        ...

    }