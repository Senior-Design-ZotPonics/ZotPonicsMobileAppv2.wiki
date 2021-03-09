## Setup
- Download Android Studio and Flutter sdk
- Put Flutter in environment variables
- In Android Studio, File -> Settings -> Languages & Frameworks -> Dart -> Dart SDK path: `FLUTTER_DIRECTORY\bin\cache\dart-sdk`
- In Android Studio, File -> Settings -> Appearance & Behavior -> System Settings -> Android SDK
  - Android SDK is saved in U:\Users\USER\AppData\Local\Android
  - In SDK Tools, download Android Emulator Hypervisor Driver for AMD Processors
  - Ran into issue with failed download, try solution in https://github.com/google/android-emulator-hypervisor-driver-for-amd-processors/issues/31
- Set up emulator in Android Studio

## Running the emulator
- In command, cd to flutter directory
- Run `flutter emulators` to view available emulators
- Run `flutter emulators --launch EMULATOR_NAME` to start emulator
- Select emulator in Android Studio
- Code
- Close command to shut down the emulator

## Exporting the app
- Supposedly, export option is under Build menu in Android Studio but I don't have that option
- Workaround: from main directory, find ...\build\app\outputs\apk\app.apk and copy that file onto an Android phone
  - https://www.thecustomdroid.com/how-to-install-apk-on-android/