## A walk-through on how to use Cuckoo for Android analysis

In order to run the analysis on Android virtual devices you need to have:

1- A Linux host machine.

2- The Android SDK.

## Installing the Android SDK
it is recommended to grab the latest Android Studio from the official page. we rely on a more recent version of AOSP's emulator, so make sure you are not running an outdated version.

To download & install the latest Android studio for Linux, head over to: https://developer.android.com/studio
and follow the installation instructions. The Android SDK folder where you installed your stuff, should be at `Android/Sdk`.

## Creating a new Android virtual device for analysis
The creation and preparation step of a virtual device for analysis is fully automated by an `init_avd` script.

You can get it using:
```
wget https://raw.githubusercontent.com/muhzii/cuckoo/master/stuff/android/init_avd.sh
```
Secondly, you need to set some environment variables before executing it:
```
# path to Android SDK folder.
export ANDROID_SDK_ROOT=~/Android/Sdk
# path to the cuckoo working directory (make sure it is initialized).
export CWD=~/.cuckoo
```
Now, you can go ahead and run the script!
```
chmod +x init_avd.sh
./init_avd.sh
```

After it's run successfully, a new virtual device will be created, initialized with the files it needs during the analysis, and has the cuckoo agent running in it. A snapshot of the device state that will be used for future analyses will be stored, as well.

**NOTE:** We support Android SDK versions >= 5.0 (both arm and x86) which go along with our dependencies, newer versions have better support overall. Make sure you pick an image with proper SDK version, when creating a new avd.

## Configuring Cuckoo
As we have prepared the virtual device for analysis, it's time to configure Cuckoo with our emulator setup.
Head over to `$cwd/conf` to edit the configuration files, particularly there are two config files which we are going to be concerned about: `cuckoo.conf` and `avd.conf`.

In `cuckoo.conf` you need the configurations for both machinery and resultserver to be like:
```
[cuckoo]
machinery = avd
[resultserver]
ip = 0.0.0.0
```

As to `avd.conf` you will need to configure the paths for the emulator and the Android debugging bridge (adb) executables, also set the label of the emulator you just created.

An example `avd.conf` with these settings may look like this:
```
[avd]
mode = headless
emulator_path = /home/muhzi/Android/Sdk/emulator/emulator
adb_path = /home/muhzi/Android/Sdk/platform-tools/adb
machines = cuckoo1

[cuckoo1]
label = Nexus_5X_API_27
platform = android
ip = 127.0.0.1
# The default snapshot created in the emulator initialization step.
snapshot = cuckoo_snapshot
# The host port as seen by the emulator, this is by design from AOSP.
resultserver_ip = 10.0.2.2
resultserver_port = 
osprofile =
```

And that's it, you are all set! :)

## Running the analysis
You are now ready to launch your Android cuckoo instance with `cuckoo -d`

After that, from another terminal do: 
```
cuckoo submit <path_to_apk>
```
To submit an APK file for analysis.