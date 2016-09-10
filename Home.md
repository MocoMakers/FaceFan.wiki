Based on this project:
www.instructables.com/id/Face-Tracking-Desk-Fan/

Except our camera is an Android phone streaming over the local network.

Resources include:
The Android app - IP Webcam
https://play.google.com/store/apps/details?id=com.pas.webcam&hl=en

http://stackoverflow.com/questions/10202801/how-to-capture-an-ip-camera-mjpeg-stream-and-replay-it-later-via-commandline

External References:
http://www.lewisroberts.com/2015/05/15/raspberry-pi-mjpeg-at-30fps/
https://wolfpaulus.com/journal/embedded/raspberrypi_webcam/
http://www.dslreports.com/forum/r27231581-capture-mjpeg-streamer-stream-to-file-NOT-jpgs

`sudo apt=get install vlc`
`vlc -vvv http://[local-IP-of-Camera]:8080/video`
`vlc -vvv http://[cameraIP]:8080/video --sout=file/ps:testing.mp4`
