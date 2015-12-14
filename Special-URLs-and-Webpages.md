# Special URLs and Webpages

## Pages

URL | File | Description
---|--- | ---
 | 404.html | This is loaded when the page requested is not found
/images | images.html | This is intended to be the gallery of the image sets available
/images/XXXXX | imageSets.html | This is where you are supposed to have the specific image set XXXXX viewed, downloaded, delete and other related tasks. This page is also very special in that there are other valid [special symbols](https://github.com/glop102/Raspberry-Pi-Camera-Ring/wiki/HTML-Special-Tags) that get parsed.
/images/XXXXX/imageName | | This is how you can view the raw image. This can also be used to embed the image into other parts of the website

## Commands

 - /pi/reboot
 - /pi/restartVideo

Command|Description
------|---------
/images/XXXXX/download | This makes an archive containing all the images in the set and sends it to you
/images/XXXXX/delete | This deletes the set XXXXX from the admin server - redirects the user to /images
/takePicture | This sends the command to the PIs to take a picture - redirects to /images/XXXXX - the set just made
/update | Sends the command to all PIs to update their software from the internet - redirects to / and wipe the list of available IP addresses
/newImageSet | makes a new image set that has no pictures in it
/capturePicture | using UDP tells the PIs to take a picture and send it back to the admin