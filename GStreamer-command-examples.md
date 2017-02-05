[Home](Home) / [Tutorials](Tutorials)

#GStreamer command examples

####Start off:

* Sample command to display a video from the default camera to the video player:

    gst-launch-1.0 v4l2src ! autovideosink 
    ####(v4l2src = Linux)

    gst-launch-1.0 autovideosrc ! autovideosink
    #### (Windows)

####Commands to save recorded videos:
* Sample command to record test video to a file

    gst-launch-1.0 -e -v videotestsrc ! videoconvert ! x264enc ! mp4mux ! filesink location="test.mp4"


    ####Updated: 

       gst-launch-1.0 -e -v autovideosrc ! videoconvert ! jpegenc ! avimux! filesink location=output.avi

    #####(Replace "autovideosrc" with "videotestsrc" to record a test video.)

       You should find your recorded video in your bin.

       Keep in mind that this does not record auido.

       

* Sample command to record video from a specified camera to a specified file video 

    TBC
* Sample command to play a specified file to the video player

    TBC

#####Revisions from Gstreamer-0.10 to Gstreamer-1.0: https://gstreamer.freedesktop.org/documentation/application-development/appendix/porting-1.0.html
