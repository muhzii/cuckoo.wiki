## A walk-through on how to use Cuckoo for Android analysis

In order to run the analysis on Android virtual devices you are going to need:

1- A Linux host machine.

2- The Android SDK, preferably the latest Android Studio from google.

3- An Android emulator device (see specs below).

4- To prepare the device for analysis.

## Installing the Android SDK
As mentioned above, it is recommended to grab the latest Android Studio from the official page, we rely on a more recent version of AOSP's emulator, so make sure you are not running an outdated version.

To download & install the latest Android studio for Linux, head over to: https://developer.android.com/studio
and follow the installation instructions. The Android SDK folder where you installed your stuff, should be at `Android/Sdk`.

## Creating Android virtual devices
We support Android SDK versions >= 5.0 (both arm and x86) which go along with our dependencies, newer versions have better support overall.

Pick a virtual image from the Android Studio's AVD manager that is suitable for your use-case (with proper SDK version) to download, then create an emulator instance from that image.

## Preparing an Android virtual device for analysis
After creating the emulator instance, it would need to be prepared before using it for analysis. During this step you will need:

1- The Android emulator up and running (start it either from Android studio GUI or via command line: `emulator @<label>`).

2- The adb binary which is installed along with the Android SDK (you may find at: `<sdk_path>/platform-tools/adb`) needs to be on your `$PATH`.

Once you have got that set-up, you can run the following commands:
```
wget https://raw.githubusercontent.com/muhzii/cuckoo/master/stuff/android/init_avd.sh
chmod +x init_avd.sh
./init_avd.sh <cwd_path>
```
Where `<cwd_path>` is the path to your cuckoo working directory (Make sure it is initialized).

At this point you have: initialized the device with all the files it needs, started the cuckoo agent, and stored a snapshot of the device state (which will later be used during the analysis).

Now, you can go ahead and close the emulator :)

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