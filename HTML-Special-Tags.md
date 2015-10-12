#Special Website Tags

The web server portion of the admin program does more than just server files, it also parses the files and replaces special tags with information. This page lists the different available tags that can be used in the html and what the format the information is given in.

## Images

### <?raspi listImageSets?>

### <?raspi listImages/XXXXX?>

NOTE: The number is XXXXX for the image set you want to look at. It must ALWAYS be 5 digits long and it must be padded with zeros on the front

### <?raspi imageSetDeleteURL/XXXXX?>

This does not seem particularly useful but it is exposed to be used if you come up with a use. This is used internally to overload the currentSet tags. This simply means that with very little effort i am simply exposing it to you while using it elsewhere.

### <?raspi imageSetDownloadURL/XXXXX?>

### <?raspi currentSetNum?>

only valid for /images/XXXXX

### <?raspi currentSetImages?>

only valid for /images/XXXXX

### <?raspi currentSetDownload?>

only valid for /images/XXXXX - this gives you a button

### <?raspi currentSetDownloadURL?>

only valid for /images/XXXXX

### <?raspi currentSetDelete?>

only valid for /images/XXXXX - this gives you a button

### <?raspi currentSetDeleteURL?>

only valid for /images/XXXXX

## PIs

### <?raspi listIPs?>

### <?raspi listPIs?>

## other

### <?raspi testFlag?>

### <?raspi debugFlag?>

### <?raspi debug?>

### <?raspi copyright?> <?raspi liscence?> <?raspi sources?>