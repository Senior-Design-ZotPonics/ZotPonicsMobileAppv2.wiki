# Planned changes
- **Icon change**
- Preset plant profiles (already added, but eventually there will be accurate plants and settings in a more appealing format)
- Growing guide with tips and common problems
- Updated menu of multiple systems, each with their independent settings like with the original app
- Shelf value will be added to json data

## Log
### Changed app icon
The kinds of icon files needed are various sizes of:
- the full icon
- the icon with a clear background
- a zoomed out version of the icon
- a zoomed out version of the icon with a clear background

I used the free program InkScape to create the base .svg file and it allows you to export the .png images in all the sizes needed without losing quality. 

Icon files are saved in `android\app\src\main\res\...` and `ios\Runner\Assets.xcassets\AppIcon.appiconset` - I checked Sid's app icon change commit to identify these files. Then to change the background color for the clear background icons, I changed the hex value in `android\app\src\main\res\values\colors.xml` and `pubspec.yaml`.

### Added multi-system functionality
I changed the existing homePage to a menu of the shelves, and copied over the old homePage into systemPage. Since I wanted to reformat the InfoCard for the homePage menu, I made shelfButton to have bigger text/icons as well as redirect the homePage to a shelf's systemPage. The systemPage, settingsPage, demoPage, and services were all updated to include shelfNumber. 