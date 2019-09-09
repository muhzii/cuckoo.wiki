## A walk-through on how to use Cuckoo for Android analysis

In order to run the analysis on Android virtual devices you need to have:

1- A Debian-based Linux host machine

2- The Android SDK.

## Installing the Android SDK
it is recommended to grab the latest Android Studio from the official page. we rely on a more recent version of AOSP's emulator, so make sure you are not running an outdated version.

To download & install the latest Android studio for Linux, head over to: https://developer.android.com/studio
and follow the installation instructions. The Android SDK folder where you installed your stuff, should be at `Android/Sdk`.

## Creating a new Android virtual device for analysis
The creation and preparation step of a virtual device for analysis is fully automated by an `init_avd` script. You can get it using:
```
wget https://raw.githubusercontent.com/muhzii/cuckoo/master/stuff/android/init_avd.py
```
This script needs to be run with superuser privileges, and needs to be given the paths for both the Android SDK and the cuckoo working directory. e.g. on how to run it:
```
sudo ./init_avd.py ~/Android/Sdk ~/.cuckoo
``` 

After it's run successfully, a new virtual device will be created, initialized with the files it needs during the analysis, and has the cuckoo agent running in it. A snapshot of the device state that shall be used for future analyses will be stored, as well.

**NOTE:** We support Android SDK versions >= 5.0 (both arm and x86) which go along with our dependencies, newer versions have better support overall. Make sure you pick an image with proper SDK version, when creating a new avd.

And that's it, you are all set! :)

## Running the analysis
You are now ready to launch your Android cuckoo instance with `cuckoo -d`

After then, from another terminal you can do: 
```
cuckoo submit <path_to_apk>
```
To submit an APK file for analysis.