Backup app (f.ex Swype) settings on unrooted device:
```
adb backup -noapk com.swype.android.inputmethod
```

Restore these settings on (possibly another) device:
```
adb restore ./backup.ab
```

Remove app
```
adb shell
mount -o rw,remount -t yaffs2 /dev/block/mtdblock3 /system
rm /system/app/your_app
rm /data/data/your_app
remove any entries in /data/system/packages.xml
remove any entries in /data/system/packages.list
edit AndroidManifest.xml and get rid of android:sharedUserId="android.uid.shared"
```