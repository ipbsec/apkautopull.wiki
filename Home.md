# APK Auto Pull (v2.0)

## About this project

APK Auto Pull is a simple bash script to reduce the manual work in pulling an APK from a connected Android device. It was born out of pulling the same set of APKs from a device multiple times a day.

## Features
* Pull single APK matching search term
* Pull all APKs matching search term
* Pull all APKS from device (use with caution) 

## Dependencies

You must have Android Debug Bridge installed, this is installed as part of of Android studio. You can read more on that here [Android Debug Bridge](https://developer.android.com/studio/command-line/adb.html)   

## Installation
No installation necessary, apkautopull is a bash script, just clone the repo. 
You may need to mark it as executable `chmod +x apkautopull`

## **Usage**

Specify a distinct name or part of the name of the application apk you want to pull, if that name is unique the apk will be pulled down to your current directory, if it is not unique you will be presented with a list of matches so you can refine your command and rerun or rerun with -m to pull matches

Single file
**`./apkautopull -s chrome`**

All matching file
**`./apkautopull -m bluetooth`**

All files!
**`./apkautopull -a`**


![](https://1.bp.blogspot.com/-jkMUZn0fad0/WqZ0LmG_PYI/AAAAAAAACGE/0lZEfensM7UsHeVyD-pxnY2feOQr6zrHgCLcBGAs/s1600/usage1.png)

Multiple matches - specify your name
![]( https://3.bp.blogspot.com/-UFo6QD95OWI/WqZ0Lt7WycI/AAAAAAAACGI/pHBJDtIYnD8mQCXIXSrSc33zsuveAu3twCLcBGAs/s1600/usage2.png)

Interactive mode (mostly for if you forget to specify an argument)
![](https://2.bp.blogspot.com/-v-8PFTq9PpE/WqZ0LgSM3mI/AAAAAAAACGM/aGM3o3gAtqoiGIF69_DUb2Zunx6kwC3QwCLcBGAs/s1600/usage3.png)

## License
Apache 2. 
Free for personal and commercial use. No warranty, liability or support.

## Upcoming Features
* Pull multiple APKs (all APKS matching or partially name argument)
* Pull all APKs

## ChangeLog
v1. initial. last update 13/3/18
 
