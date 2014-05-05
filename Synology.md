### Useful paths
`/volumeX/@appstore/*`: package homes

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

### Links

* [How to Migrate between Synology Systems](http://forum.synology.com/wiki/index.php/How_to_Migrate_between_Synology_Systems)  
* [Install Optware](http://forum.synology.com/wiki/index.php/Overview_on_modifying_the_Synology_Server,_bootstrap,_ipkg_etc#ipkg)  
* [Spindown](http://forum.synology.com/wiki/index.php/Spindown_issues)
* [Working with indexes](http://wacha.ch/wiki/synology)