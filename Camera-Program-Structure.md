# Camera Program Structure

 - 2 threads 1) listen for commands 2) send video on certain port
 - recieves commnad, will work on that ignoring any connections to it until it is done
 - when taking a PIC, stops video, takes full resolution PIC, restarts video, send back PIC