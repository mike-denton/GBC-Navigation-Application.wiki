# Project Summary
This project was made to help new students/visitors to easily navigate through the Casa Loma campus. GBC-Navigation-Application (GBC-Navigate) supports Android devices and is available on Google Play Store.

* Android: https://play.google.com/store/apps/details?id=com.gbc.navigation

The App is developed using the **Ionic Framework** which is cross-platform, made to run for **Apple and Android** devices without having to deal with separate mobile Operating Systems. More information on Ionic can be found here: https://ionicframework.com/ 

GBC-Navigate was developed using the **JavaScript programming language**, prototype made with the **Angular Framework** using the same programming language which has been integrated with the Ionic Framework. More information about Angular can be found here: https://angular.io/

Floor plans are located in the **final branch**: https://github.com/mike-denton/GBC-Navigation-Application/tree/final/src/assets/images. **PNG** image format is preferred to work with the **HTML Canvas**. A required image pixel size of; **Height: 839 and Width: 651**. Text on images are static with the help of online imaging tools. 

The origin/destination paths are tools available upon utilizing the HTML Canvas. **Paths are static** and are reliant on the use of **X and Y coordinates**. An in-detail explanation can be found on the **"Development" page**

Testing the App is generally on the web browser and emulators. Device emulators requires specific hardware and software, **Android depends on Java Development Kit (JDK) and Gradle** available online for Linux, macOS, and Windows. However **IOS strictly requires the development only on macOS**.
***
# Running the Project

## Required Packages
* `npm install -g @angular/cli `

***
### ANGULAR PACKAGE - IMPORTANT NOTE:
Other versions with Angular provided issues with building and running during development.
To prevent this, copy and paste the following into your `package.json`: 
* `"@angular-devkit/architect": "~0.801.2"`
* `"@angular-devkit/build-angular": "^0.801.2"`
***

* `npm install -g ionic`
* `npm install -g native-run`
* `npm install -g cordova`

## To Build and Run on Mobile Devices
* `ionic cordova run android`
* `ionic cordova run ios`

***
### ANDROID and IOS - IMPORTANT NOTE:
Requirements to work with **Android Devices**:
* Follow all instructions and setup **Cordova** - https://ionicframework.com/docs/developing/android 
* Java SE Development Kit 8 - https://www.oracle.com/java/technologies/javase-jdk8-downloads.html
* Android Studio is required to setup the emulator - https://developer.android.com/studio#downloads

Requirements to work with **IOS Devices**:
* Xcode (Available only for Apple devices)
* Follow all instructions and setup **Cordova** - https://ionicframework.com/docs/developing/ios#running-with-the-ionic-cli

To check if IOS and Android requirements are met:
* `ionic cordova requirements android`
* `ionic cordova requirements ios`
***

## Developing on the web
* `ionic serve`