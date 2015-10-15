### website

make it presentable - namely do the things below

add elements that are throughout the site
 - nevigation menu - make it load from central file

add video stream preview page

add buttons and commands on a page on a per pi basis somehow
 - perhaps list the IP addresses, then common buttons that call javascript
 - this means that the click to select an IP needs javascript

Make the front page mainly the page to visit to use the system

### admin

change UDP to iterate through interfaces so not always bound to eth0
http://atastypixel.com/blog/the-making-of-talkie-multi-interface-broadcasting-and-multicast/

have each image set dowloadable via an archive of some sort (zip or 7z ?)

send PI commands
 - reboot
 - restart video feed
 - shutdown (for the end of the day)

periodically re-poll to make sure all PIs are reachable and nothing weird has happened

### camera

have respond to periodic update polls from the admin
 - so we know it is still connected
 - if not respond, then remove from list of available

Split the file into several
 - Camera - handles stills and video stream
 - TCP - recieve commands and send file
 - UDP - recieve commands only

-------- unknown below

change to progmatic way to take pictures
 - possibly use the source for raspistill
 - attempt to use the uv4l package that exposes the camera as a v4l2 device - best performance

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