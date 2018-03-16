**You must have developer options and USB debugging enabled on the device.**

Download the official package for your OS from the [Android Developer Web site](https://developer.android.com/studio/releases/platform-tools.html).

Extract the downloaded zip package.

Follow the steps for your OS:

* [Linux](https://github.com/TilesOrganization/support/wiki/How-to-use-ADB-to-grant-permissions/#linux)

* [Windows 10](https://github.com/TilesOrganization/support/wiki/How-to-use-ADB-to-grant-permissions/#windows-10)


***

### Linux

Open a terminal session and follow 3 steps:

**Check if the device is connected**

_If adb is not in your PATH, you should cd to the extracted folder._

Enter this command in a terminal session:

```
adb devices
```

_This is how the output should look like:_

![](https://github.com/TilesOrganization/support/blob/master/adb_process/adb_process_01_linux.png)



**Grant WRITE_SECURE_SETTINGS permission**  

Enter this command in a terminal session:

```
adb shell pm grant com.rascarlo.granular.immersive.mode android.permission.WRITE_SECURE_SETTINGS
```

_This is how the output should look like:_

![](https://github.com/TilesOrganization/support/blob/master/adb_process/adb_process_02_linux.png)

**Check for granted permissions**  

Enter this command in a terminal session:

```
adb shell dumpsys package com.rascarlo.granular.immersive.mode
```

If you see **android.permission.WRITE_SECURE_SETTINGS: granted=true** and/or **android.permission.DUMP: granted=true** in the install permissions list, you are done.


***

### Windows 10

_Screenshots taken on a virtualbox with Windows 10._

Use the file manager to navigate to the folder where the zip package has been downloaded.

![](https://github.com/rascarlo/GranularImmersiveMode/blob/master/adb_process_windows_10/adb_process_01_windows10.png)

Extract the zip package.

![](https://github.com/rascarlo/GranularImmersiveMode/blob/master/adb_process_windows_10/adb_process_02_windows10.png)

Enter the folder of the extracted package.

![](https://github.com/rascarlo/GranularImmersiveMode/blob/master/adb_process_windows_10/adb_process_03_windows10.png)


Open PowerShell window here. You can use SHIFT+right click. Or you can search the internet if you like to read more about it.

![](https://github.com/rascarlo/GranularImmersiveMode/blob/master/adb_process_windows_10/adb_process_04_windows10.png)

This is the PowerShell window.

![](https://github.com/rascarlo/GranularImmersiveMode/blob/master/adb_process_windows_10/adb_process_05_windows10.png)

Enter the following command and hit ENTER:

`.\adb devices`

![](https://github.com/rascarlo/GranularImmersiveMode/blob/master/adb_process_windows_10/adb_process_06_windows10.png)


Enter the following command and hit ENTER:

`.\adb shell pm grant com.rascarlo.granular.immersive.mode android.permission.WRITE_SECURE_SETTINGS`

![](https://github.com/rascarlo/GranularImmersiveMode/blob/master/adb_process_windows_10/adb_process_07_windows10.png)

___

**Official SDK Platform Tools**  is available for Windows, Mac and Linux [here](https://developer.android.com/studio/releases/platform-tools.html)

**WRITE_SECURE_SETTINGS** permission documentation is available [here](https://developer.android.com/reference/android/Manifest.permission.html#WRITE_SECURE_SETTINGS)

**Android Device Bridge (adb)** documentation is available [here](https://developer.android.com/studio/command-line/adb.html)