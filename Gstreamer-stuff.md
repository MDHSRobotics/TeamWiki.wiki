### All testing done on ubuntu-based machine running linuxmint 18.1 Cinnamon 3.2.6


Input- `gst-launch-1.0 -vv -e autovideosrc ! "video/x-raw,width=352,height=288,framerate=25/1"\ ! queue ! x264enc speed-preset=1 ! h264parse ! mpegtsmux ! rtpmp2tpay ! udpsink host=127.0.0.1 port=5004`

Output- `WARNING: erroneous pipeline: could not parse caps "video/x-raw,width=352,height=288,framerate=25/1\"`

---

Input- `gst-launch-1.0 -vv -e v4l2src device=/dev/video0 ! "video/x-raw,width=352,height=288,framerate=25/1"\ ! queue ! x264enc speed-preset=1 ! h264parse ! mpegtsmux ! rtpmp2tpay ! udpsink host=192.255.10.41 port=5004`

Output- `WARNING: erroneous pipeline: could not parse caps "video/x-raw,width=352,height=288,framerate=25/1\"`

---

Input- `gst-launch-1.0 -v videotestsrc ! tee name=tee tee. ! autovideosink tee. ! queue ! x264enc tune=4 ! h264parse ! mpegtsmux ! rtpmp2tpay ! udpsink host=127.0.0.1 port=5004` 

This gave me a preview window of the colored bars and a snow thing in the bottom corner, however it was not moving and I was unable to tune into it with VLC. For VLC, I did Open Network-->rtp://127.0.0.1 . Doing this gave me the VLC cone on a black screen (but no error codes so that's nice). I also tried rtp://@5004 and this didn't work either.

---

Input- `gst-launch videotestsrc ! ffenc_mpeg4 ! rtpmp4vpay ! udpsink host=127.0.0.1 port=5004`

Output- `Setting pipeline to PAUSED ...`
`Pipeline is PREROLLING ...`
`Pipeline is PREROLLED ...`
`Setting pipeline to PLAYING ...`
`New clock: GstSystemClock`

So then I tried to receive it on VLC (network stream rtp://@127.0.0.1) but it didn't like it, giving me the error code 
`SDP required:
A description in SDP format is required to receive the RTP stream. Note that rtp:// URIs cannot work with dynamic RTP payload format (96).`

---

Input- `gst-launch-1.0 -vv -e v4l2src device=/dev/video0  \
! videoscale \
! "video/x-raw,width=1280,height=720,framerate=10/1" \
! queue  \
! x264enc \
! h264parse \
! rtph264pay config-interval=10 pt=96 \
! udpsink host=127.0.0.1 port=5004`

This got the camera to turn on, however I was still unable to open it in VLC using any of the previous network addresses (rtp://@127.0.0.1 , rtp://127.0.0.1 , rtp://@127.0.0.1:5004 , rtp://@5004 )

