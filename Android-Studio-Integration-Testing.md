# Table of Contents

* [Install Android Studio](#install-android-studio)
* [Android Studio Phone Emulator](#android-studio-phone-emulator)
    * [Setup Emulator](#setup-emulator)
    * [Test an APK](#test-an-apk)
* [Integration Testing](#integration-testing)
    * [monkeyrunner](#monkeyrunner)
    * [Robot Framework](#robot-framework)

# Install Android Studio

* Directions are found at https://developer.android.com/studio
* On Windows, accept the defaults 

> [Table of Contents](#table-of-contents)

# Android Studio Phone Emulator

## Setup Emulator

If the AVD Manager is already present in the Tools Menu, this section is not necessary. 

1. Start New Project
2. Empty new project with no steps, and accept the default everything
3. Go to Settings and search for "AVD" to help ensure it shows up in the proper menus
    1. Select it
    2. Accept the changes
4. Go To Tools --> AVD Manager
5. Create Virtual Device
6. Phone type as Pixel 2 (or another if desired)
7. Choose Pie API (or another if desired)
    1. Accept all the things 
    2. Download it before proceeding
    3. Downloading and installing may take some time
    4. Click Finish
8. Verify Config (Can rename to something meaningful like "name01")
9. Finish the setup
10. Now it is available!
11. Push the Play Button in the Virtual Device Description if it is not already running
12. Open the phone

> [Table of Contents](#table-of-contents)

## Test an APK

1. Procure the APK with which to test
2. Start the Emulator Phone (directions to create are provided above within [Setup Emulator](#setup-emulator))
3. Drag and Drop the APK onto the phone
    1. Will install to the phone
    2. Windows Save location will be similar to "C:\Users\user\.android\avd\name01.avd"
4. Open the Application just installed 
    1. Left Click "Home" and "Swipe Up" to find it
    2. Click the Application
    3. Can add to home screen by dragging it there

> [Table of Contents](#table-of-contents)

# Integration Testing

## monkeyrunner

* Android Studio "monkeyrunner" could be good for this type of task
* https://developer.android.com/studio/test/monkeyrunner/index.html

> [Table of Contents](#table-of-contents)

## Robot Framework

* Robot Framework could also be useful for this type of task
* https://robotframework.org/
* Can use the Gherkin Syntax: https://cucumber.io/docs/gherkin/reference/

> [Table of Contents](#table-of-contents)
