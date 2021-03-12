# Planned changes
- **Icon change**
- **Preset plant profiles**
- **Growing guide with tips and common problems**
- **Updated menu of multiple systems, each with their independent settings like with the original app**
- **Shelf value will be added to json data**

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

### Multi-system functionality for local server
With the shift from pythonanywhere to a local Pi server, the server URL is an easy change to the Pi's address in services.dart.

### Basic grow guide menus
The homePage now has a guide button in the upper right corner that leads to the growGuide menu of various guide topics. For now, the topics are: an overview of hydroponics, getting started with ZotPonics, recommended plants for hydroponic gardening, and how to maintain the system. I figure that these topic sub-menus will vary in structure based on their content, so I'm just giving them all their own modules. The sub-menus will eventually need to be filled with actual information, but I just have placeholders for now.

### Create/delete profiles
The profile features we need to implement are to create, delete, load, and possibly edit. Since there was already a way to edit settings and save them on the settingsPage, I didn't want to add another edit option. The create button will save the current settings under the user-specified name, which has to be a new name not already in the existing profiles. The new profile name either needs to allow numbers in the name or should be prevented from having numbers, which I'll decide later. The delete button will show a drop-down menu of the user's created profiles, which they can select and it'll be removed from the list. And each profile now comes with a load button to load the associated settings, but I'll work on the actual load configuration in the future. 

I thought about it for a while, and I hope that this is a clear design. Users will edit and save settings on the settingsPage, which can avoid the use of profiles for those who don't want them. And for those who do want them, there are default profiles available as well as the options to create new profiles and delete them. My only worry is that the profile creation process might be confusing - users will have to edit settings and save them on one page, and then save again with the create button. If I don't think of a cleaner process, I'll just make sure to state it clearly on the growing guide.

### Create/delete profiles w/ full functionality
There were a few verification features that I didn't fully implement with the last commit and now they're fixed. The delete drop-down menu had an error where it would look for the recently deleted profile when deleting again, and that was fixed by resetting the deleteName variable. The load button also works now that I copied over the postSettings() function. And when a profile is loaded, there is now a confirmation pop-up and a proper refresh of settingsPage. I wanted to add an error pop-up for invalid profile names, but I couldn't currently find a way to use the snackBar on an AlertDialog.

### Moved demoPage and rearranged settingsPage
The demoPage wasn't that important, and I thought it was cluttering up the menus by having one for each shelf. So now it can be accessed from the homePage and will switch the same kinds of actuators on every shelf on/off all at once. Now the settingsPage only has the profilePage submenu, and I moved it to a bottom bar menu. That way, the actions that can be done on the settingsPage are all in one place.

### Updated hydroponicsOverview
I added some public domain hydroponics pictures to make the guide look nicer. That required updating pubspec.yaml with the file paths.

### Updated hydroponicGardening
Just basic plant information for the recommended plants.

### Removed nutrientRatio factor and updated profile settings
After checking with the backend team, we confirmed that nutrientRatio has no sensors and decided to take it out of the settings. I also changed and filled out the plant profiles based on the recommendations in the guide.

### Commented out demo features
Backend doesn't currently include demo features, so I took it out to avoid error messages.

### Moved notifications and baseLevel to homePage
The notifications used to be on systemPage, but it's messier to have that code there. Also, baseLevel is repetitive when it's the same for the whole system, so I moved that to homePage too. The look of the homePage wasn't quite the same, and I stretched the size of shelfButton to compensate. Currently though, still not 100% confident that the notifications are working. I tested it at a specific time and it worked, but I can't say whether the biweekly settings are fully working yet.

### Filled out complete grow guide
The growing guide is now complete! It could always use more advice, but at least now each page has something to say. I also fixed a small error where the settingsPage wouldn't update after loading a profile - easy addition of setState() to the push call. And I noticed an error popping up with services, since the backend team updated their code and the post function is looking for a now non-existent nutrient ratio. That was fixed by placing a dummy value in the CGWriting class, though it should be discussed with the backend team whether we need the nutrient ratio at all.

### Created .apk file
There was not a lot of clear documentation on how to do this. I added a section to the **How to run Flutter in Android Studio** page for the solution that worked for me. Essentially, once the .apk file is created, Android users should be able to copy the file into their phone's internal storage and install it using a file explorer. I tested it, and the phone works with the installed app when disconnected from my computer.

### Fixed profile temperatures and save setting function
When I set the profiles, I forgot that they were supposed to be in Celsius. Now that's fixed, as well as an issue I noticed where the save button on the settingsPage wasn't triggering the pop-up message.