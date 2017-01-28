[Home](Home) / [Tutorials](Tutorials)

#GStreamer command examples

####Example gstreamer commands:
    gst-launch-1.0 -e -v videotestsrc ! videoconvert ! x264enc ! mp4mux ! filesink location="test.mp4"