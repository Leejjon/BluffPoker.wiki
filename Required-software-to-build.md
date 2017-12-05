I had to reinstall my laptop and all applications. Decided to make a list of stuff you need so I hopefully don't need to search for it next time. If you need to do all these things it will most likely cost you 3-4 hours because of all the waiting and getting distracted. 

## General purpose tools:
* Firefox for browsing the web (first thing you do when you have installed windows): https://www.mozilla.org/en-US/firefox/new/
  * Adblock plus for actually being able to visit websites without dying from advertisements: https://adblockplus.org/
* Notepad++ for reading/editing any text files: https://notepad-plus-plus.org/download/v7.3.1.html
* 7-zip for unzipping, also useful to look into jar, war and apk files: http://www.7-zip.org/
* VLC player for playing any audio/video: http://www.videolan.org/vlc/
* Gimp for editing images (not as good as Photoshop but free and I got used to it): https://www.gimp.org/downloads/

## Tools for Java development
* Git for version control: https://git-scm.com/
* Sourcetree (optional) for browsing through branches and commits easily: https://www.sourcetreeapp.com/
* TortoiseGit (optional) for making it easy to see what projects are in version control and which aren't. Also really easy to view history of files and folders (for which Sourcetree sucks, but it is doable to watch history from Netbeans/IntelliJ): https://tortoisegit.org/download/
* Java Development Kit (version 8, latest update) for compiling the code: http://www.oracle.com/technetwork/java/javase/downloads/jdk8
* Maven (optional) for building the applications (NetBeans comes with maven installed, but I also want to be able to run maven commands from the command line): https://maven.apache.org/download.cgi
  * Extract it on the C drive with 7-zip (not program files, that will give permission problems)
  * In the File Explorer, right click "This PC" and choose properties. 
  * Click on Advanced System Settings.
  * Go to the Advanced tab.
  * Click on Environment Variables
  * Make a new user variable called "JAVA_HOME" with the path to your jdk installation (mine is C:\Program Files\Java\jdk1.8.0_121)
  * Make a new user variable called "MAVEN_HOME" with the path to your maven distribution you just extracted it (mine is C:\apache-maven-3.3.9)
  * Edit the "Path" user variable and add %JAVA_HOME%/bin;%MAVEN_HOME%/bin; to the start of the value that is already there.
  * Open up a command prompt and type "mvn -version" to verify if it is picked up.
* Android Studio IDE & Android SDK for developing Android apps: https://developer.android.com/studio/index.html
  * In the installation wizard, I usually install my Android SDK in C:\Users\Leejjon\Android\ instead of their default location (some AppData folder which I sometimes just delete to free space since other Applications tend to put a lot of crap in that). Already deleted the Android SDK by accident once.
  * Add an ANDROID_HOME user variable and add ;%ANDROID_HOME%\platform-tools;%ANDROID_HOME%\tools; to the Path variable.
* NetBeans for developing standard Java applications: https://netbeans.org/downloads/ (pick the Java EE version because that also includes web stuff like HTML, JavaScript etc)
* IntelliJ for developing any kind of Java applications. Since Netbeans does not have good Android support this is the best option for multi platform development.(use the free community edition): https://www.jetbrains.com/idea/download/#section=windows
  * JRebel for Android free (Means you can update java code to your app while it runs! Make sure you choose the free version and not 14 days trial): https://zeroturnaround.com/software/jrebel-for-android/free/
  * Lombok plugin for IntelliJ. Lombok makes Java less verbose with annotations. 

## Tools for iOS development (from a Windows machine with a Mac as a remote build slave to sign the app).
* Intel Multi OS Engine plugin for IntelliJ (can be on Windows), Go to File -> Settings -> Plugins -> Browse repositories and install the "Multi-OS Engine plugin."
* XCode, has to be the latest version from the Apple Store. You need a Mac for this.
* In XCode, go to XCode -> Preferences -> Account and Click the + sign to add your Apple account. Let XCode automatically manage your certificates and app signing.
* Follow this guide to set up your Mac for remote builds: https://doc.multi-os-engine.org/multi-os-engine/3_getting_started/3_remote_build/remote_build.html (Btw: when generating an ssh key and saving it as a file, do not give it a passphrase. Also don't create a moeremotebuild keystore but simply use the login keystore.
* Before running the project for the first time, it's best to compile the project directly on a mac once, and then open the generated xcode project in xcode once and set the correct team etc. After that you can use remote build.