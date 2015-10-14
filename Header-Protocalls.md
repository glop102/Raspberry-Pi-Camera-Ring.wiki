# Headers

This page documents the entirety of the header sections of the communications with the system. Since this system is meant to work with a person's browser, the custom headers follow a similar style to HTTP. There are 2 types of headers, the standard HTTP header and the RASPI header.

## HTTP

This header is very trimmed down in terms of what is looked at. The first line is usually all we need to see to make decisions on. Additional functionality may be added later, but for now we only care about a few things. Below are some examples for reference. (note: \r\n is used to distinguish lines)

Client Request
 - GET / HTTP/1.1
 - GET /images HTTP/1.1

Client Commands
 - GET /images/001/delete HTTP/1.1
 - GET /capturePicture HTTP/1.1

Server Response
 - HTTP/1.1 200 OK
 - HTTP/1.1 404 Not Found

## RASPI

This is very similar to a stripped down version of HTTP. It starts out with an identification of being a PI and what job it is doing. This is for either Admin->Camera or vice versa. This is intended for inter-system communications.

First Line
 - RASPI CAMERA
 - RASPI PROJECTOR
 - RASPI ADMIN

Afterwards on the next line it will send the command that the connection is being made for. Look at the commands section of the special URLs page.
 - IMAGE SEND
 - IMAGE TAKE
 - VIDEO RESTART
 - REBOOT
 - REPORTING
 - GROUP SET CAMERA
 - PROJECTOR ON
 - PROJECTOR OFF