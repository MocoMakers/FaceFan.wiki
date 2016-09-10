Based on this project:<br>
www.instructables.com/id/Face-Tracking-Desk-Fan/<br>
<br>
Except our camera is an Android phone streaming over the local network.<br>
<br>
Resources include:<br>
The Android app - IP Webcam<br>
https://play.google.com/store/apps/details?id=com.pas.webcam&hl=en<br>
<br>
http://stackoverflow.com/questions/10202801/how-to-capture-an-ip-camera-mjpeg-stream-and-replay-it-later-via-commandline<br>
<br><br>
External References:<br>
http://www.lewisroberts.com/2015/05/15/raspberry-pi-mjpeg-at-30fps/<br>
https://wolfpaulus.com/journal/embedded/raspberrypi_webcam/<br>
http://www.dslreports.com/forum/r27231581-capture-mjpeg-streamer-stream-to-file-NOT-jpgs<br>
<br>
`sudo apt=get install vlc`<br>
`vlc -vvv http://[local-IP-of-Camera]:8080/video`<br>
`vlc -vvv http://[cameraIP]:8080/video --sout=file/ps:testing.mp4`<br>
`https://www.raspberrypi.org/forums/viewtopic.php?t=125367`<br>
`wget -O file.jpeg http://[cameraIP]:8080`<br>
