[Home](Home) / [References](References)

#Understanding HolySee

HolySee is Team4141's framework for vision processing.  The framework consists of 3 main components
* __MSee__ - This module is implemented in Java and is a wrapper around CSee that coordinates communications between the vision processing system and the RoboRio.  This is implemented in Java in order to reuse the web sockets framework developed in MaterBot.  This component also manages DNSSD, camera discovery, and vision system configuration.

   ![](https://github.com/MDHSRobotics/TeamWiki/blob/master/images/MSee%20Conceptual%20Architecture.png)

* __CSee__ - This module is implemented in C++.  Using JNI, this module is embedded in MSee.  This module does complex image processing functions like object identification, object tracking, video streaming. It is dependent on the OpenCV and gstreamer libraries


   ![](https://github.com/MDHSRobotics/TeamWiki/blob/master/images/CSee%20Conceptual%20Architecture.png)

* __ISee__ - This module is a UI component on the driver console that enables the operator to select views from the vision system to observe.  Due to bandwidth constraints, the system will stream only 1 view at a time.  There can be multiple video sources and each can be processed enabling many views for each video source.



##Design Goals
* Support multiple video sources
* Enabling video processing of each video source using OpenCV
* Enable the operator to see raw video source
* Enable operator to see processed video
* Enable operator to configure video system
* Enable video system to send messages to RoboRio
* Enable RoboRio to configure video system

##Operating Note
DNSSD is used to detect the presence of RoboRio and to announce HolySee as a video system to RoboRio.  Whichever detects the other first can initiate a connection to the other.  After a connection is established, the sequence diagram below describes key interactions:

   ![](https://github.com/MDHSRobotics/TeamWiki/blob/master/images/CV%20Startup%20Sequence.png)

