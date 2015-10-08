# Headers

This page documents the entirety of the header sections of the communications with the system. Since this system is meant to work with a person's browser, the custom headers follow a similar style. There are 2 types of headers, the standard HTTP header and the RASPI header

## HTTP

This header is very trimmed down in terms of what is looked at. The first line is usually all we need to see to make decisions on.

Client Request
 - GET / HTTP/1.1
 - GET /images HTTP/1.1
 - GET /gallery HTTP/1.1
 - GET /images/001 HTTP/1.1
 - POST /capturePicture HTTP/1.1
 - POST /preview/192.168.1.4 HTTP/1.1
 - GET /preview HTTP/1.1

Server Response
 - HTTP/1.1 200 OK
 - HTTP/1.1 404 Not Found

## RASPI

This is very similar to a stripped down version of HTTP. It starts out with an identification of being a PI and what job it is doing.

Client
 - RASPI CAMERA
 - RASPI PROJECTOR
 - RASPI ADMIN

Afterwards on the next line it will send the command that the connection is being made for.
 - IMAGE SEND
 - IMAGE TAKE
 - IMAGE PREVIEW
 - VIDEO STREAM
 - REBOOT
 - GROUP SET CAMERA
 - PROJECTOR ON
 - PROJECTOR OFF