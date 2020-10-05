# Table of Contents

* [Install Android Studio](#install-android-studio)
* [Android Studio Phone Emulator](#android-studio-phone-emulator)
    * [Setup Emulator](#setup-emulator)
    * [Test an APK](#test-an-apk)
* [Integration Testing](#integration-testing)
    * [Robot Framework](#robot-framework)
        * [About Robot Framework](#about-robot-framework)
        * [Robot Framework Installation](#robot-framework-installation)
        * [Use Appium to Inspect APK Elements](#use-appium-to-inspect-apk-elements)
        * [Run a Robot File](#run-a-robot-file)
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
    2. Windows Save location will be similar to `C:\Users\user\.android\avd\name01.avd`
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
    * Detailed Information about Tags, etc.: http://serhatbolsu.github.io/robotframework-appiumlibrary/AppiumLibrary.html
* Can use the Gherkin Syntax: https://cucumber.io/docs/gherkin/reference/
* This website has some nice getting started information: https://www.pentalog.com/blog/mobile-automation-with-robot-framework-and-appium
* Useful training is available on LinkedIn Learning:
    * Robot Framework Test Automation: Level 1 ( https://www.linkedin.com/learning/robot-framework-test-automation-level-1-selenium )
    * Robot Framework Test Automation: Level 2 ( https://www.linkedin.com/learning/robot-framework-test-automation-level-2 )
* Additional Information about testing with Forms can be located at: https://softwareengineering.stackexchange.com/questions/334618/acceptance-testing-form-fields-with-robot-framework

> [Table of Contents](#table-of-contents)

### Robot Framework Installation

`***` **_Note_: Install these items as Administrator to avoid future issues** `***`

* Install Python with pip: https://www.python.org/downloads/windows/
* Install Wheel: `pip install wheel` (see https://wheel.readthedocs.io/en/stable/installing.html)
* Install Node.js if necessary (may take a bit of time): https://nodejs.org/en/
    * Select to include Chocolatey when prompted -OR-
    * Install Chocolatey: https://chocolatey.org/install
* Install Robot Framework: `pip install robotframework`
* Install Robot Framework Appium Library: `pip install robotframework-appiumlibrary`
* Install Appium Command Line Tools: 
    * See http://appium.io/docs/en/about-appium/getting-started/ for details
    * Appium: `npm install -g appium`
    * Set these Environment Variables:
        * `ANDROID_HOME: C:\Users\username\AppData\Local\Android\Sdk`
        * `JAVA_HOME: C:\Program Files (x86)\Java\jre1.8.0_201`
        * `PATH: ADD %JAVA_HOME%\bin`
    * Appium Doctor: `npm install -g appium-doctor`
* Verify Appium setup for Android usage: `appium-doctor --android`
* Install Appium Desktop: https://github.com/appium/appium-desktop
* Information about UIAutomator with Appium: http://appium.io/docs/en/drivers/android-uiautomator2/index.html#the-uiautomator2-driver-for-android

> [Table of Contents](#table-of-contents)

### Use Appium to Inspect APK Elements
* Start Emulated Device and ensure that Developer Settings are Turned On
    * This can vary by Android Version
    * Directions for various version can be found on the Android Studio Website: https://developer.android.com/studio/debug/dev-options
* Verify Devices:
```
C:\Users\username\AppData\Local\Android\Sdk\platform-tools>adb devices
List of devices attached
device-name   device
```
* Start Appium Desktop and Start a Server with all the Defaults
* Need to get the App info to inspect the App: 
    * Open the App you want on the Emulated phone (This example uses Calculator)
    * On CMD (see https://www.toolsqa.com/mobile-automation/appium/how-to-find-apppackage-and-appactivity-for-apk-file/ for details): 
```
C:\Users\username\AppData\Local\Android\Sdk\platform-tools>adb shell
generic_x86_arm:/ $ 
generic_x86_arm:/ $ dumpsys window windows | grep -E 'mCurrentFocus|mFocusedApp'
  mCurrentFocus=Window{abc123 u0 com.android.calculator2/com.android.calculator2.Calculator}
  mFocusedApp=AppWindowToken{def456 token=Token{ghi789 ActivityRecord{jkl012 u0 com.android.calculator2/.Calculator t16}}}
generic_x86_arm:/ $
```
* Use all of this info to help fill out this section in the Appium Search
```
{
  "platformName": "Android",
  "platformVersion": "9.0",
  "deviceName": "device-name",
  "automationName": "UiAutomator2",
  "appPackage": "com.android.calculator2",
  "appActivity": "com.android.calculator2.Calculator"
}
```
* Should now be able to inspect the App in the interface to acquire id, Xpath, etc. data for elements in the App
    * These are used to create the Robot Framework tests 
    * About Xpath: https://www.w3schools.com/xml/xpath_intro.asp

> [Table of Contents](#table-of-contents)

### Run a Robot File

After inspecting an App, a Robot file can be created. 

Robot Files are named as `filename.robot`.

Robot Files are run as `robot filename.robot`.

This is a sample Robot File for the Calculator App (named `testcalc.robot`):
```
*** Settings ***
Documentation  Test Cases for evaluation of a proper setup with 
...   RobotFramework, AppiumLibrary, and Emulated Android Phone
...   
...   This will solve the equation 2+4 and present 6 as the answer
...   
...   Various Click styles are presented for examples
...   
...   A screenshot will be saved to the working directory before closing

Library     AppiumLibrary  

*** Variables ***
${LOCAL_APPIUM_SERVER}    http://localhost:4723/wd/hub

*** Keywords ***
Open the Application
    Open Application    ${LOCAL_APPIUM_SERVER}    platformName=android    platformVersion=9.0    
        ...    deviceName=emulator-5554    automationName=uiautomator2
        ...    appPackage=com.android.calculator2    appActivity=com.android.calculator2.Calculator

Enter the Equation
    Click Element    id=com.android.calculator2:id/digit_2
    Click Element    accessibility_id=plus
    Click Element    xpath=//android.widget.LinearLayout[@content-desc="Numbers and basic operations"]/android.view.ViewGroup[1]/android.widget.Button[4]

Solve the Equation
    Click Element At Coordinates    600    1600 

Close the Application
    Capture Page Screenshot
    Close Application 

*** Test Cases ***
Valid Open and Close the Calculator
    Open the Application
    Enter the Equation
    Solve the Equation
    Close the Application

```

This can be run using `robot testcalc.robot`.
In the directory where this file is present, the following files will be created:
* `appium-screenshot-1.png` 
* `log.html`
* `output.xml`
* `report.html`
 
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


