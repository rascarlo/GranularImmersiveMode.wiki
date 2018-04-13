If your device has root, you can use a terminal app to grant the permission. You can use [Termux](https://termux.com/), it is awesome.

**invoke su**  

Enter this command in a terminal session:

```
su
```

You should see a dialog asking for confirmation to grant superuser privileges to the terminal app. You should confirm.


**Grant WRITE_SECURE_SETTINGS permission**  

Enter this command in a terminal session:

```
pm grant com.rascarlo.granular.immersive.mode android.permission.WRITE_SECURE_SETTINGS
```


___


**Official SDK Platform Tools**  is available for Windows, Mac and Linux [here](https://developer.android.com/studio/releases/platform-tools.html)

**WRITE_SECURE_SETTINGS** permission documentation is available [here](https://developer.android.com/reference/android/Manifest.permission.html#WRITE_SECURE_SETTINGS)

**Android Device Bridge (adb)** documentation is available [here](https://developer.android.com/studio/command-line/adb.html)