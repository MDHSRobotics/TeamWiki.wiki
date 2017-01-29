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

#### Add folders to the include section of your build settings
   * /usr/include/gstreamer-1.0
   * /usr/include/glib-2.0
   * /usr/lib/x86_64-linux-gnu/glib-2.0/include