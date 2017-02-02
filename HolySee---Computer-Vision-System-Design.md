[Home](Home) / [References](References)

#HolySee -  Computer Vision System Design

HolySee is Team4141's computer vision system.  It is designe to run on a separate co-processor, such as the Tegra TX1. It is composed of 3 parts, MSee (the agent that runs on the co-processer, CSee (image processing and video streaming native components), and iSee (UI). 

####Block Architecture
![HolySee Block Architecture](https://github.com/MDHSRobotics/TeamWiki/blob/master/images/CV%20Block%20Arch.png)

1. __MSee__ a Java application which is the orchestrator of the vision system.  
   * MSee manages system configuration
   * MSee discovers connected input devices (cameras and lidar)
   * MSee discovers Roborio presence and established a communication channel with RoboRio (WebSockets)
   * MSee encapsulates CSee, the native implementation of the vision processing and streaming pipeline
   * MSee enables control over which channel is streamed to the operator console
   
1. __CSee__  a c++ shared library which contains C++ (native) image processing (OpenCV) and video streaming (gstreamer) libraries and custom code required for computer vision and augmented reality.

1. __ISee__  UI components running on the operator console.
   * ISee enables the operator to select which channel is streamed from the robot to the console
   * ISee provides the operator with a video streamer viewer to view the selected feed
   

###Streaming Pipeline Architecture
Core to the image processing solution is a high performance streaming pipeline and image processing functions.  __Gstreamer__ was selected for the streaming pipeline library because it provided a large collection of ready made high performance components that could be reused.  as a set of libraries because they are high performance and have been widely adopted.  __OpenCV__ was selected for the image processing because they provided a variety of tools that facilitate image processing development and leverage GPU acceleration.  In addition, GRIP, a tool provided by FRC to faclitate image processing filter design and tuning, generates OpenCV code to implement designed filters.  In order to manage the bandwidth consumption, only 1 video feed at a time is selected to be streamed to the operator console.

The CV pipeline is a configurable pipeline that enables multiple devices to be connected into the system. Currently cameras and LIDAR devices are supported. Each device can be configured into the pipeline with a few options:

![camera segment](https://github.com/MDHSRobotics/TeamWiki/blob/master/images/Video_CV_Segment.png)
note: highlighed components denotes custom components which are differentiated from gstreamer components.

   * __Cameras__ can be configured to have a raw video feed available for the operator to view
   * __Cameras__ can be configured to have an augmented reality view
   * __Cameras__ can be configured to have a custom appsink which can enable the computer vision system to interact directly with the robot

![lidar segment](https://github.com/MDHSRobotics/TeamWiki/blob/master/images/Lidar_CV_Segment.png)
note: highlighed components denotes custom components which are differentiated from gstreamer components.

   * __Lidars__ can be configured to have an augmented reality view
   * __Lidars__ can be configured to have a custom appsink which can enable the computer vision system to interact directly with the robot
   * __Lidars__ can be configured to save the data to file

In the following example, a lidar and a camera are both connected in the system.  Each device is configured with each of the above features enabled.

![CV Pipeline](https://github.com/MDHSRobotics/TeamWiki/blob/master/images/CV_Pipeline.png)


#### see [CV Development](CV Development) for details regarding developing required custom components.