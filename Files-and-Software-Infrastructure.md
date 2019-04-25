Within each computer there is a set of critical files and software that must be maintained. In general, these computers should be able to run the following software as long as they are using a modern version of Ubuntu.

If changes need to be made to one of the linux computers, this can be done remotely via SSH as long as the computer attempting this connection is on Clemson's campus or attempting to access through the VPN. Alternatively, "Ubuntu" is installed via the Linux Subsystem for Windows onto the Computer Engineer's account on the new Music Director PC.

### 130.127.17.4 (George)

Software

```
apache2
icecast2
letsencrypt
mysql
php5
phpmyadmin
samba
```

Files

```
/etc/
├── apache2/
│   ├── sites-available/
│   │   ├── 000-default
│   │   ├── dev.wsbf.net
│   │   └── wsbf.net
│   ├── sites-enabled/
│   │   └── ... (symlinks to files in sites-available/)
│   └── apache2.conf
├── php5/apache2/
│   └── php.ini
└── samba/
    └── smb.conf

/home/compe/
├── certbot-auto
└── RIPPED_MUSIC/
    ├── albums/
    └── carts/

/var/www/
├── blog/
├── camera/
├── wsbf/
│   └── client_build/dj/storage
│       │   (symlinks to appropriate drives)
│       ├── music -> Jemaine
│       └── shows -> Bret*
├── Bret/     (mount)
└── Jemaine/  (mount)
```

*shows currently points to Jemaine, as that's where recently archived shows are saving. These need to be moved to Bret and have the script updated.

### 130.127.17.5 (Automatrix)

Software

```
ZAutomate
```

Files

```
/hompe/compe/
└── zautomate

/hompe/dj/Desktop/
└── (shortcut to start ZAutomate)
```

### 130.127.17.6 (Transcode)

Software

```
darkice
```

Files

```
/home/compe/
├── darkice.cfg
└── README.txt

/usr/local/bin/
└── darkice_start_on_boot.sh
```

### 130.127.17.39 (John)

Software

```
samba
streamripper
```

Files

```
/etc/samba/
└── smb.conf

/usr/local/bin/
└── streamripper_start_on_boot.sh
```

### 130.127.17.42 (Ringo)

Software

```
automysqlbackup
mysql
```

Files

```
/etc/defaults
└── automysqlbackup
```

### (Music Director)

Software

```
dbPoweramp Batch Ripper (License info obtained from computer@wsbf.net)
```
