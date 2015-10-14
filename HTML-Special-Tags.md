#Special Website Tags

The web server portion of the admin program does more than just server files, it also parses the files and replaces special tags with information. This page lists the different available tags that can be used in the html and what the format the information is given in.

## Images

Tag | Description
---- | ----
<?raspi listImageSets?> | Gives a list of all the image sets available
<?raspi listImages/XXXXX?> | gives a list of all the images in the image set XXXXX
<?raspi imageSetDeleteURL/XXXXX?> | This does not seem particularly useful but it is exposed to be used if you come up with a use. This is used internally to overload the currentSet tags. This simply means that with very little effort i am simply exposing it to you while using it elsewhere.
<?raspi imageSetDownloadURL/XXXXX?> | same as above
 | 
<?raspi currentSetNum?> | this is a special tag, only valid in the webpage imageSets.html
<?raspi currentSetImages?> | same as above
<?raspi currentSetDownload?> | same as above - this gives you a button
<?raspi currentSetDownloadURL?> | same as above - this is just the url - raw text
<?raspi currentSetDelete?> | same as above - this gives you a button
<?raspi currentSetDeleteURL?> | same as above - this is just the url - raw text

## PIs

Tag | Description
---- | ---
<?raspi listIPs?> | This gives just a list of IP addresses of connected PIs
<?raspi listPIs?> | gives a list of IP addresses and the job assoiated with them (eg CAMERA)

## other

<?raspi testFlag?>

<?raspi debugFlag?>

<?raspi debug?>

### <?raspi copyright?> <?raspi liscence?> <?raspi sources?>