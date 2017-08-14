Here I have a list for stuff I forget every time.

# How to update the gradle version?
Run
`./gradlew wrapper --gradle-version=3.3`

# How to collect bluffpoker logging?
Install the following app: https://play.google.com/store/apps/details?id=org.jtb.alogcat

If you don't have your phone rooted, you need to grant the app access via the adb commmand so it is allowed to collect logs from other apps (like bluffpoker in this case):
`adb shell pm grant org.jtb.alogcat android.permission.READ_LOGS`

Then in the aLogcat screen, search for "bluffpoker".

`:ios-moe:moeLaunch
Waiting for iOS Device...
Launching:
ERROR: Failed to get debug server (debugserver_error_t returned -256)
:ios-moe:moeLaunch FAILED
Command failed: [C:\Program Files\Java\jdk1.8.0_121\bin\java.exe, -Dfile.encoding=windows-1252, -Duser.country=US, -Duser.language=en, -Duser.variant, -jar, C:\Users\Leejjon\.moe\moe-sdk-1.3.6\tools\ios-device.jar, --udid=2b1d20bcdce77256647e7b49ce858aa594888a2f, --app-path=C:\Users\Leejjon\IdeaProjects\BluffPoker\ios-moe\build\moe\xcodebuild\Debug-iphoneos\my-gdx-game.app, --wait-for-device, --launch-arg=-args, --install-mode=runonly]


FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':ios-moe:moeLaunch'.
> Process exited with non-zero exit value

* Try:
Run with --stacktrace option to get the stack trace. Run with --info or --debug option to get more log output.

BUILD FAILED`