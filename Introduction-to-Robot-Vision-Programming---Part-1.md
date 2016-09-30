[Home](Home) / [References](References)

#Introduction to  Robot Vision Programming - Part 1

This guide will detail how to do simple computer vision programming.  The tool set used is the Java OpenCV 3.1 library.  The Java library is a thin wrapper over the c++ openCV native implementation with very little performance difference over it's native counterpart.  Since the team has more experience with Java, the Java version of OpenCV is selected.

This document assumes that the reader is familiar with [Robot Vision Concepts](Robot Vision Concepts).

###Prerequisite
* Eclipse - IDE
* OpenCV 3.1 - computer vision library

###Setup up your environment
After you have eclipse installed and you have downloaded the OpenCV library to your development environment, follow the instructions in [Using OpenCV Java with Eclipse](http://docs.opencv.org/3.0-beta/doc/tutorials/introduction/java_eclipse/java_eclipse.html) guide to configure your eclipse environment to develop and run OpenCV programs.  This guide also includes a sample program to test that the set up is completed correctly.  Complete the steps in the guide and confirm that you can run the program with no errors and that your program produces the expected output.

###Installing OpenCV 3 on the RoboRio
1. Connect the RoboRio to a network with access to the internet
1. Follow the directions in the [How to SSH and SFTP into the RoboRio tutorial](How to SSH and SFTP into the RoboRio) and the [RobotPy OpenCV Package page](https://github.com/robotpy/roborio-opencv) to to set up the RobotPy opkg feed on your RoboRIO
1. SSH into the RoboRio and issue the following commands

   ```
    opkg update
    opkg upgrade
   ```
1. 

###Framework selection
* Based on on insights from [QtMultimedia, FFMpeg, Gstreamer: comparing multimedia frameworks](http://www.ulduzsoft.com/2016/06/qtmultimedia-ffmpeg-gstreamer-comparing-multimedia-frameworks/) and other posts it appears that FFMpeg framework resolves into smaller runtime, which is a benefit.
* [Broadcasting with FFServer and FFMpeg](https://trac.ffmpeg.org/wiki/ffserver)

###Configure FFServer and FFMPeg as input into OpenCV
* see [How to Capture Video Stream with OpenCV](http://stackoverflow.com/questions/26691189/how-to-capture-video-stream-with-opencv-python) StackOverflow post for hints
* see [Interface between OpenCV and FFMpeg](http://ffmpeg.gusari.org/viewtopic.php?f=11&t=947) post for hints

###Configure OpenCV to stream output to UDP socket
* See [sending opencv frames through udp socket](http://answers.opencv.org/question/69123/sending-opencv-frames-through-udp-socket-python/) guide for hints
* see [jlibrtp](https://github.com/sqrsystems/jlibrtp) for java rtp implementation

###Capturing images at a specicied periodic rate
* [java util concurrent ScheduledThreadPoolExecutor example](https://examples.javacodegeeks.com/core-java/util/concurrent/scheduledthreadpoolexecutor/java-util-concurrent-scheduledthreadpoolexecutor-example/)
* [OpenCV 3.1 javadocs](http://docs.opencv.org/java/3.1.0/index.html?org/opencv/videoio/VideoCapture.html)