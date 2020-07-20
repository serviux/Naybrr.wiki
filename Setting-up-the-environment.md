# Downloading QT
information retrieved from: 
* [https://doc.qt.io/qt-5/android-getting-started.html](https://doc.qt.io/qt-5/android-getting-started.html)
* [https://doc.qt.io/qtcreator/creator-developing-android.html#specifying-android-device-settings](https://doc.qt.io/qtcreator/creator-developing-android.html#specifying-android-device-settings)

* Precede to [https://www.qt.io/download](https://www.qt.io/download) and make sure to download the open source version
* Run the installer, and create or login to your QT Account
*  Agree to the terms and conditions and select that you are an individual not using QT for any company
![](https://github.com/jcorm714/Naybrr/blob/master/Docs/Pictures/TermsAndConditions.png)

***

* Select Installation path

* Select components for MinGW 32-bit, and Android.  Note more can be installed later buy running the installer again
![](https://github.com/jcorm714/Naybrr/blob/master/Docs/Pictures/Components.png)

***

* Note: we will not be using MinGW, but it much quicker for testing the install.

## Testing QT installation
* Run QT Creator
* create a new project by going to file->new project
* Select Application (QT) -> Qt Widgets Application

![](https://github.com/jcorm714/Naybrr/blob/master/Docs/Pictures/NewProject.png)

* Give the project a name

![](https://github.com/jcorm714/Naybrr/blob/master/Docs/Pictures/Name.png)

* Note the details page, here this creates the Mainwindow file which is similar to the MainActivity in Android

![](https://github.com/jcorm714/Naybrr/blob/master/Docs/Pictures/MainWindow.png)

* Select the Kit for MinGW, Note: I have more stuff installed, so I might have more kits

![](https://github.com/jcorm714/Naybrr/blob/master/Docs/Pictures/Kits.png)

* Finish and create the project
* Run the project

![](https://github.com/jcorm714/Naybrr/blob/master/Docs/Pictures/Run.png)

* Application should look like this:

![](https://github.com/jcorm714/Naybrr/blob/master/Docs/Pictures/Application.png)

# Installing Java
* In order for Qt to interact with Android studio, Java 8 needs to be installed.
* An oracle account is needed to download the JDK
* [https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html)
* I recommend restarting your computer after the installation of Java is complete

# Installing Android Studio
* Android studio can be installed from: [https://developer.android.com/studio/](https://developer.android.com/studio/)
* Android studio will install mostly everything for Qt to develop Android apps. 
* After Android Studio is done installing, make sure the following is installed:
* Note they can be found under Tools->SDK Manager

![](https://github.com/jcorm714/Naybrr/blob/master/Docs/Pictures/AStudioReq1.png)

![](https://github.com/jcorm714/Naybrr/blob/master/Docs/Pictures/SDKTools.png)


* Note the Google USB Driver is only needed if you plan on running on a physical device, not an emulator.
