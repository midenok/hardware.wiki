Backup app (f.ex Swype) settings on unrooted device:
```
adb backup -noapk com.swype.android.inputmethod
```

Restore these settings on (possibly another) device:
```
adb restore ./backup.ab
```