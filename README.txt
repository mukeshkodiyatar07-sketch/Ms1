MS BROWSER - ANDROID PROJECT
=============================

This is a native Android browser project using Android WebView.

FEATURES
- Google search and URL navigation
- Desktop-site user agent enabled by default
- Multiple independent WebView tabs
- Back, forward, reload and home
- Bookmarks and history saved locally
- DownloadManager integration
- Colourful gradient interface and speed-dial home page

BUILD
1. Install Android Studio on a Windows, Mac or Linux computer.
2. Open Android Studio and choose Open.
3. Select the MSBrowserAndroid folder (the folder containing settings.gradle).
4. Allow Gradle sync and install any requested Android SDK Platform 35.
5. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
6. Find the APK using the 'locate' link shown by Android Studio.
7. Transfer the APK to your Android phone and install it.
   You may need to allow installation from that file manager.

NOTES
- This source project is not itself a compiled APK.
- Desktop mode changes the WebView user agent and viewport settings.
  Some websites may still adapt their layouts based on their own detection.
- Android Studio and an internet connection are required to build.
