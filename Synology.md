### Paths and binaries info
- `/volumeX/@appstore/*`: package homes
- `/volumeX/@appstore/DownloadStation/bin/synobttool`: this one starts transmission

### PostgreSQL databases
```
$ /usr/bin/psql -l
                                List of databases
      Name      |  Owner   | Encoding  | Collate | Ctype |   Access privileges
----------------+----------+-----------+---------+-------+-----------------------
 download       | postgres | SQL_ASCII | C       | C     |
 mediaserver    | postgres | SQL_ASCII | C       | C     |
 photo          | postgres | SQL_ASCII | C       | C     |
 postgres       | postgres | SQL_ASCII | C       | C     |
 synolog        | postgres | SQL_ASCII | C       | C     |
 template0      | postgres | SQL_ASCII | C       | C     | =c/postgres          +
                |          |           |         |       | postgres=CTc/postgres
 template1      | postgres | SQL_ASCII | C       | C     | postgres=CTc/postgres+
                |          |           |         |       | =c/postgres
 video_metadata | postgres | SQL_ASCII | C       | C     |
(8 rows)
```

### Download station location of default save folder
```
$ /usr/bin/psql download
psql (9.3.3)
Type "help" for help.

download=# \d
                     List of relations
 Schema |            Name            |   Type   |  Owner
--------+----------------------------+----------+----------
 public | download_queue             | table    | postgres
 public | download_queue_task_id_seq | sequence | postgres
 public | rss_feed                   | table    | postgres
 public | rss_feed_id_seq            | sequence | postgres
 public | rss_filter                 | table    | postgres
 public | rss_filter_id_seq          | sequence | postgres
 public | rss_item                   | table    | postgres
 public | rss_item_id_seq            | sequence | postgres
 public | sysconf                    | table    | postgres
 public | user_setting               | table    | postgres
(10 rows)

download=# select * from user_setting;
 username | uid  |    share_folder    | user_disabled | delete_watchtorrent | watchfolder | enable_watchffolder
----------+------+--------------------+---------------+---------------------+-------------+---------------------
 admin    | 1024 | share2/learn/music | f             | f                   |             | f
(1 row)

download=#
```
### Leds off at night (works on DS211j)

[crontab](https://raw.github.com/lkde/hardware/master/synology/crontab)  
[leds.sh](https://raw.github.com/lkde/hardware/master/synology/leds.sh)

### How to install optware-devel

Since [this](http://blog.debruin.org/post/2012/03/19/Minor-optware-flaw-with-optware-devel-package) bug, you need to replace `wget` with `wget-ssl` by hand:
```
ipkg install libidn
ipkg download wget-ssl
ipkg remove wget
ipkg install wget-ssl_*.ipk
ipkg install optware-devel
```

### Reindexing dir
Usually indexing is done automatically when you work in Web interface or via windows share. But it won't work if you do changes from shell. In nutshell, what you have to do is just run the command:
```
synoindex -A "`pwd`"
```
from the dir you made changes. If dir was already indexed, it is enough to run:
```
synoindex -R "`pwd`"
```
Check file `/var/spool/syno_indexing_queue` for mistakes. You can
```
killall synoindexd
killall synoindexscand
```
to forcefully stop current indexing (they will be restarted and start reading `syno_indexing_queue` again).

### Links

* [How to Migrate between Synology Systems](http://forum.synology.com/wiki/index.php/How_to_Migrate_between_Synology_Systems)  
* [Install Optware](http://forum.synology.com/wiki/index.php/Overview_on_modifying_the_Synology_Server,_bootstrap,_ipkg_etc#ipkg)  
* [Spindown](http://forum.synology.com/wiki/index.php/Spindown_issues)
* [Working with indexes](http://wacha.ch/wiki/synology)