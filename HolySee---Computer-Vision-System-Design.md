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
   