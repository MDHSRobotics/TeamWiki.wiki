[Home](Home) / [Tutorials](Tutorials)

#Creating a C++ GStreamer project in Eclipse

This page lists out the steps necessary to set up your Eclipse environment for gstreamer c++ applications.

##1.  Create a c++ Project

Create a C++ project in Eclipse using the standard approach. Set your active configuration to Release

##2.  Add required include paths in your project's c++ build settings

The command `pkg-config --cflags gstreamer-1.0` gives you the required dependencies and the order they need to be added in.  The command returns the following.  
```
-pthread -I/usr/include/gstreamer-1.0 -I/usr/include/glib-2.0 -I/usr/lib/x86_64-linux-gnu/glib-2.0/include 
```

#### Add the following include folders in the __Includes__ section of your C++ compiler build settings
   * /usr/include/gstreamer-1.0
   * /usr/include/glib-2.0
   * /usr/lib/x86_64-linux-gnu/glib-2.0/include

#### Add `pthread` as another optimization flag in the __Optimization__ section of your C++ compiler build settings

##3.  Add links to required libraries in your project's c++ build settings

The command `pkg-config --libs gstreamer-1.0` gives you the required dependencies and the order they need to be added in.  The command returns the following.  
```
-pthread -I/usr/include/gstreamer-1.0 -I/usr/include/glib-2.0 -I/usr/lib/x86_64-linux-gnu/glib-2.0/include 
```

#### Add the following include folders in the __Includes__ section of your C++ compiler build settings
   * /usr/include/gstreamer-1.0
   * /usr/include/glib-2.0
   * /usr/lib/x86_64-linux-gnu/glib-2.0/include

#### Add `pthread` as another optimization flag in the __Optimization__ section of your C++ compiler build settings
