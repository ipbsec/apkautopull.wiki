# APK Auto Pull

## About this project

APK Auto Pull is a simple bash script to reduce the manual work in pulling an APK from a connected Android device. It was born out of pulling the same set of APKs from a device multiple times a day. 

## Dependencies

You must have Android Debug Bridge installed, this is installed as part of of Android studio. You can read more on that here [Android Debug Bridge](https://developer.android.com/studio/command-line/adb.html)   

## Usage

There are two main modes to run in - auto and interactive. It is recommended to use auto as it allows you to work with a single command. In either mode, you must specify a distinct name or part of the name of the application apk you want to pull, if that name is unique the apk will be pulled down to your current directory, if it is not unique you will be presented with a list of matches so you can refine your command and rerun.


`./apkautopull chrome`

![(https://ibb.co/fdCVOS)]
![(https://ibb.co/fOygV7)]
![(https://ibb.co/hDJ4iS)]







 
