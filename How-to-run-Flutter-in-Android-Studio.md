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
- From main mobile app directory, find ...\build\app\outputs\apk\app.apk and copy that file onto an Android phone
  - Not sure how newer phones might deal with this, but I copied the .apk file directly into the Internal Storage folder and used a file explorer app to find the file and install the app
- Many guides say to build the .apk, but don't clarify where to find that option. I found the above workaround, but it might be important to take note of those instructions
  - File -> Profile or Debug APK -> navigate to ...\build\app\outputs\apk\app.apk and select the .apk file
  - In the app.apk window, Build -> Generate Signed Bundle / APK
  - Select APK for a manual installation, and Bundle for the Play Store
  - Create a new key and keep it somewhere in the main directory
  - If all goes well, the file will be in ...\build\app\outputs\apk\release