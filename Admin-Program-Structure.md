# Admin Program Structure

The Admin program is the hub and glue of the operation. It starts out simply by receiving a new connection, making a new thread to handle it, reading the header, branching out the work. The connections that come in are supposed to be any device on the network requesting the webpage or sending commands.

## web server

The webserver is one of the jobs of the admin program. It provides useful user interactions such as camera control and information. The admin program filters out web browsers looking for the html pages by looking at the HTTP header. It knows it is an HTTP header because it will use GET to request a page. This keyword at the beginning of the stream is used to differentiate it from a PI and is passed to the webserver services.

The webserver services receives the header that was first read before the decision to be passed here. The header is looked at to see what path the client is requesting. It is looked up in a list of hard codded options to see if there is anything special that should be done, such as send a command. If there is no special hard codded thing to do, then the path is prepended with 'www' and the file loaded from the www directory is sent back.

There is a special case when dealing with this logic chain, when a file is not found. The file is attempted to be loaded, but not able to be so, and as such we try to load a different file; 'www/404.html'. This is supposed to be the 404 page to handle such cases, and it is encouraged to have a link back to the home page.

### www directory

 - reads files from here IF and ONLY IF there is no hard-coded path
 - each file is to be read and then modified in-stream
 - there are specific symbols that will get replaced like how PHP does it - see the wiki page for a list

### images directory

 - contains other directories that are the photo sets
 - this is not ever directly seen on the web-browser side, but the /images url will redirect to /images.html
 - the images.html page should have the special tag to load the list of available image sets
 - each image set has a page for it at /images/XXXXX where XXXXX is the 0-padded number (eg 00004)
 - each image set's page should show all the images and have a download button where it will give back an archive of all the images
 - the image set's archive download url is /images/XXXXX/zip

## Raspberry Pi Connection

This is a mainly internal set of information that you probably don't really need to worry about as a user. This handles all connection types the PIs have with the admin, sending and receiving.

 - first connection to the network the PIs report to the admin that they are online
 - until they connect the first time, the PIs simply keep trying to reach the admin
 - there is a global list of IP addresses of PIs that have reported in as connected
 - the global list is used to send commands to all of them and give info to the website and stuff