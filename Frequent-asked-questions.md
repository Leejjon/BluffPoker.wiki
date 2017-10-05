Here I have a list for stuff I forget every time.

# How to update the gradle version?
Run
`./gradlew wrapper --gradle-version=3.3`

# How to collect bluffpoker logging?
Install the following app: https://play.google.com/store/apps/details?id=org.jtb.alogcat

If you don't have your phone rooted, you need to grant the app access via the adb commmand so it is allowed to collect logs from other apps (like bluffpoker in this case):
`adb shell pm grant org.jtb.alogcat android.permission.READ_LOGS`

Then in the aLogcat screen, search for "bluffpoker".

# Failed to get debug server (debugserver_error_t returned -256) when deploying on iOS device from Windows.
Connect the iOS device to the OS X host, run the application so that XCode will install the debug server again.

# iOS build on mac mini via Android Studio gets stuck at "Verifying".
Cancel the build and kill the Java process with the Activity Manager. Open the xcode project with xcode and run it from there once. After that you should be able to run it again from Android Studio.
See the post of "Alexey S" on: https://software.intel.com/en-us/forums/multi-os-engine/topic/605792

# Reason: Incompatible library version: libimobiledevice.dylib requires version 8.0.0 or later, but liblzma.5.dylib provides version 6.0.0
Install [brew](https://brew.sh/index_nl.html)
Type `brew install xz`

Source of solution: https://discuss.multi-os-engine.org/t/moe-1-4-0-with-xcode-9-support-is-available-for-testing/1224/5