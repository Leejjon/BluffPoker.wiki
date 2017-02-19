Here I have a list for stuff I forget every time.

# How to upgrade the gradle version?
Run
`./gradlew wrapper --gradle-version=3.3`

# How to collect bluffpoker logging?
Install the following app: https://play.google.com/store/apps/details?id=org.jtb.alogcat

If you don't have your phone rooted, you need to grant the app access via the adb commmand so it is allowed to collect logs from other apps (like bluffpoker in this case):
`adb shell pm grant org.jtb.alogcat android.permission.READ_LOGS`

Then in the aLogcat screen, search for "bluffpoker".