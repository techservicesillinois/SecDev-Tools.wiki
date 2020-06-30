# Table of Contents

* [Install Android Studio](#install-android-studio)
* [Android Studio Phone Emulator](#android-studio-phone-emulator)
    * [Setup Emulator](#setup-emulator)
    * [Test an APK](#test-an-apk)
* [Integration Testing](#integration-testing)
    * [Robot Framework](#robot-framework)
        * [About Robot Framework](#about-robot-framework)
        * [Robot Framework Installation](#robot-framework-installation)
    * [monkeyrunner](#monkeyrunner)
        * [About monkeyrunner](#about-monkeyrunner)
        * [monkeyrunner Installation](#monkeyrunner-installation)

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

## Robot Framework

### About Robot Framework

* Robot Framework could also be useful for this type of task
* https://robotframework.org/
* Libraries are crucial for this task: https://robotframework.org/#libraries
* For Android, we are looking at the AppiumLibrary: https://github.com/serhatbolsu/robotframework-appiumlibrary
    * This should be usable with UI Automator
        * UI Automator: https://developer.android.com/training/testing/ui-automator
        * Old was merged to AppiumLibrary: https://pypi.org/project/robotframework-extendedappiumlibrary/
        * Appium: http://appium.io/docs/en/about-appium/getting-started/?lang=en
    * Detailed Information: http://serhatbolsu.github.io/robotframework-appiumlibrary/AppiumLibrary.html
* Can use the Gherkin Syntax: https://cucumber.io/docs/gherkin/reference/
* This website has some nice getting started information: https://www.pentalog.com/blog/mobile-automation-with-robot-framework-and-appium

> [Table of Contents](#table-of-contents)

### Robot Framework Installation

_Note_: Install these items as Administrator to avoid future issues

* Install Python with pip: https://www.python.org/downloads/windows/
* Install Wheel: pip install wheel (see https://wheel.readthedocs.io/en/stable/installing.html)
* Install Chocolatey: https://chocolatey.org/install
* Install Robot Framework: pip install robotframework
* Install Robot Framework Appium Library: pip install robotframework-appiumlibrary
* Install Node.js if necessary (may take a bit of time): https://nodejs.org/en/
* Install Appium Command Line Tools: 
    * See http://appium.io/docs/en/about-appium/getting-started/ for details
    * Appium: npm install -g appium
    * Set these Environment Variables:
        * ANDROID_HOME: C:\Users\username\AppData\Local\Android\Sdk
        * JAVA_HOME: C:\Program Files (x86)\Java\jre1.8.0_201\bin
        * PATH: ADD %JAVA_HOME%\bin
    * Appium Doctor: npm install -g appium-doctor
* Verify Appium setup for Android usage: appium-doctor --android
* Install Appium Desktop: https://github.com/appium/appium-desktop
* Information about UIAutomator with Appium: http://appium.io/docs/en/drivers/android-uiautomator2/index.html#the-uiautomator2-driver-for-android

> [Table of Contents](#table-of-contents)

## monkeyrunner

_Note_: We are no longer pursuing this as an option

### About monkeyrunner

* Android Studio "monkeyrunner" could be good for this type of task
* https://developer.android.com/studio/test/monkeyrunner/index.html
* May need to install monkeyrunner if this path does not exist: "C:\Users\username\AppData\Local\Android\Sdk\tools"
* This link was very useful for the Installation: https://stackoverflow.com/questions/60542645/cannot-find-monkeyrunner-file-after-installing-android-sdk-and-downloading-com
* This link may provide some additional setup assistance: https://medium.com/@soonsantos/guide-to-run-monkeyrunner-e9363f36bca4
* These links present a basic tutorial: 
    * Part 1: https://chanakaudaya.wordpress.com/2012/03/31/android-testing-with-monkeyrunner-a-monkeyrunner-tutorial/
    * Part 2: https://chanakaudaya.wordpress.com/2012/03/31/android-testing-with-monkeyrunner-a-monkeyrunner-tutorial-part-ii/
    * Followup: http://androidtesting.blogspot.com/2012/04/monkeyrunner-tutorial-running-tests-on.html

> [Table of Contents](#table-of-contents)

### monkeyrunner Installation

1. Go to Tools --> SDK Manager
2. In Android SDK, select the SDK Tools tab
3. Uncheck "Hide Obsolete Packages"
4. Check the "Android SDK Tools (Obsolete)" option
    - Note: Can do general updates here
    - Note: Can select other items if they are useful
5. Click Apply once selections are complete
6. Accept All the Things to proceed if prompted
7. Click Finish to complete the installation process
8. monkeyrunner.bat should now be present at "C:\Users\username\AppData\Local\Android\Sdk\tools\bin"

> [Table of Contents](#table-of-contents)


