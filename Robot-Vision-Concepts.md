[Home](Home) / [References](References)

#Robot Vision Concepts

###Objective
The objective of this document is to lay out basic Robot Vision concepts.  

###Introduction
Robot Vision is a tool that can significantly increase the capabilities of a robot.  At its core, robot vision is about using cameras as sensors that enables a robot to perceive more about its environment.  Cameras can be used to identify objects, track objects, calculate distances, identify freinds / foes, etc.  

There are essentially two flavors of robot vision:  Computer Vision proper and Augmented Reality.  Computer Vision is about processing the video feeds, and sending information to the robot that the robot can act upon in order to achieve a task, e.g. target is 20 ft away, bearing 20 degrees.  Augmented Reality is more focus on sending information for the operator to consume overlay-ed upon what the camera is seeing.  This can greatly enhance operator capabilities.  Both are very useful.

###Conceptual System Architecture 
The key components of any robot vision system are:
* __Camera__ To capture images that can be processed
* __Image Processor__ To process images
* __Streaming Server__ To transmit video streams to components and/or the operator

There are many possible topologies to connect and stream video information, see [](). There are several constraining factors that can influence the topology selection.  
__Latency__ - It is most optimal to minimize the latency between video capture and output of video processing, especially in robotics, where real-time feedback can be critical for the human operator or for control loops.
__Bandwidth__ - There is limited bandwidth allocated to each robot during a match.  Concurrently streaming multiple streams to multiple clients from multiple feeds is probably not realistic.
__Processing Power__ - On board computing power is limited, on board processing should be minimized, whenever possible.

Given these constraints, a topology that minimizes the number video streams and minimizes the number of processes that need to run on the on board processors should be favored.  Minimizing the components and processes will also help to minimize latency, along with careful selection of encoding format, resolution, video quality and processing tasks.



#####Things to think about
* [RobotPy opencv31 build for RoboRio announcement](https://robotpy.github.io/2016/01/09/RobotPy-2016-now-available/) 
* [RobotPy opkg feed](http://www.tortall.net/~robotpy/feeds/2016) which contains an opencv31 build that can be deployed to the RoboRio
* [Negligible latency using OpenCV and UDP](https://github.com/chenxiaoqino/udp-image-streaming)