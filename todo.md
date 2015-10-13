### admin

archive make and download

send PI commands
 - reboot
 - restart video feed

### camera

-------- unknown below

change to progmatic way to take pictures
 - probably use the source for raspistill

how make video stream
 - run in seperate thread than listen socket
 - get the uv4l stuff working in a way i expect

how take picture with very brief video stream interuption
 - current issue seems to be time to save the image to disk
 - this seems to not be mitigatable
 - the video stream stuff depends mostly on the major point above

 - http://raspberrypi.stackexchange.com/questions/7446/how-can-i-stream-h-264-video-from-the-raspberry-pi-camera-module-via-a-web-serve
 - VLC plugin thing - http://www.recantha.co.uk/blog/?p=4165
 - WebRTC - http://www.linux-projects.org/modules/sections/index.php?op=viewarticle&artid=17