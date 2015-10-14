# Headers

This page documents the entirety of the header sections of the communications with the system. Since this system is meant to work with a person's browser, the custom headers follow a similar style to HTTP. There are 2 types of headers, the standard HTTP header and the RASPI header.

## HTTP

This header is very trimmed down in terms of what is looked at. The first line is usually all we need to see to make decisions on. Additional functionality may be added later, but for now we only care about a few things.

Client Request
 - GET / HTTP/1.1
 - GET /images HTTP/1.1
 - GET /images/001 HTTP/1.1
 - GET /images/001/zip HTTP/1.1

Client Commands
 - GET /images/001/delete HTTP/1.1
 - GET /capturePicture HTTP/1.1

Server Response
 - HTTP/1.1 200 OK
 - HTTP/1.1 404 Not Found
 - HTTP/1.1 301 Moved Permanently
 -- Location: http://www.example.org/

### Special URLs

 - / - main homepage where all the controls are. This will house the preview video stream, the list of connected PIs, the control for each PI, links to other pages, ETC
 - /images - This is a link of all the image SETS are. A new set is created every time the person tells the system to capture pictures
 - /images/001 - display a grid of all the images in image set 001. The number just has to match the name of the folder that the images are saved in
 - /images/001/delete - loading this will make the server delete the photo set 001. This removes the folder and all the images inside
 - /images/001/zip - gives a zip file back that contains all the files inside the image set
 - /capturePicture - a load of this will make the system force all the PIs to stop the video stream, take a picture, restart the video stream.

## RASPI

This is very similar to a stripped down version of HTTP. It starts out with an identification of being a PI and what job it is doing.

First Line
 - RASPI CAMERA
 - RASPI PROJECTOR
 - RASPI ADMIN

Afterwards on the next line it will send the command that the connection is being made for.
 - IMAGE SEND
 - IMAGE TAKE
 - VIDEO RESTART
 - REBOOT
 - REPORTING
 - GROUP SET CAMERA
 - PROJECTOR ON
 - PROJECTOR OFF