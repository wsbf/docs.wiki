All of WSBF's hardware resources are located in the WSBF suite. They are listed below by IP address:

### 130.127.17.2 (Paul)

Paul is a Windows server who runs an RDS program for the radio stream.

* Paul also currently has the old site for `wsbf.clemson.edu` and some other old but possibly important files that need to be sorted through.

### 130.127.17.4 (George)

George is the web server. George runs the Apache web server, the MySQL database, and Icecast, which serves the audio stream from Transcode. George mounts ZAutoLib through John, and also hosts RIPPED_MUSIC with Samba, so that albums and carts can be transferred remotely.

### 130.127.17.5 (Automatrix)

Automatrix is the Linux machine in Studio A. It runs ZAutomate, which includes Automation, the DJ Studio, and the Cart Machine. Automatrix mounts ZAutoLib through John.

### 130.127.17.6 (Transcode)

Transcode is a Linux machine currently located in Studio B. It runs Darkice, which digitizes and streams the audio signal from Studio A to the web server.

### 130.127.17.39 (John)

John is the archiver. John records everything that is on air and writes each show to a file. John also mounts the raid arrays hosting files for other computers and as archives using samba from /media.
#### /dev/sdd1 (Jemaine - Formerly ZAutoLib)
This drive holds a complete backup of the music library, which is used by ZAutomate so that DJ's can play PSAs, Tracks digitally, and for Automation. It also holds recent show archives.
#### /dev/sdc1 (Bret - Formerly Archibald)
This drive holds older show archives, and a duplicate manual backup of the music library.


### 130.127.17.40

This machine doesn't have a name, but it is the Windows machine in Studio A. It runs the online logbook for DJs and the webcam.

Currently, the two computers in Studio A share a keyboard and mouse (probably by some kind of USB splitter magic), and they each run a program called Synergy that tracks the mouse crossing screens. Automatrix could assume the functions of this Windows machine, and remove the need for Synergy, but there is a risk that DJs browsing the Internet on Automatrix might play audio from a web page that would be inadvertently put on air.

### 130.127.17.42 (Ringo)

Ringo is the replication slave for the MySQL database on George. Ringo runs a copy of the database and updates it whenever the master database updates. Ringo also creates periodic backups of the database with `automysqlbackup`.

__TODO__: Of course, there is more hardware involved in transmitting the audio stream from Studio A to the studio hub in Studio B and the transmitter shack on Kite Hill, but they are generally managed by the Chief Engineer. At some point the backup automation computer in the shack should be documented here.
