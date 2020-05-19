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