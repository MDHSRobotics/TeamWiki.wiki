[Home](Home) / [Tutorials](Tutorials)

#How to enable a user account to use USB in Linux

In Linux, user accounts need to be authorized to use USB.  See [ROS Answers post on enabling user to use USB for RPLidar](http://answers.ros.org/question/199561/rplidar-driver-installation-problem-on-ubuntu/) fo details on how to enable it.

####Command
```
sudo gpasswd --add ${USER} dialout
```