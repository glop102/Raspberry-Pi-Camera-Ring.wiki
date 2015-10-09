# Admin Program Structure

The Admin program is the hub and glue of the operation.

## web server
### www directory

 - reads files from here IF and ONLY IF there is no hard-coded path
 - each file is to be read as is and then modified in stream
 - there are specific symbols that will get replaced like how PHP does it

### images directory

 - contains other directories that are the photo sets
 - this is a hard-coded set of urls and so take precedence over the www directory