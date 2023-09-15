## Install Flutter

Right now I using on Windows:
 
* Flutter 3.0.5
* Android SDK version 33.0.0
* Visual Studio Community 2019 16.11.17
* Android Studio (version 2021.2)
* VS Code (version 1.53.2)

Open https://docs.flutter.dev/get-started/install and follow installation guide related to your OS

Basically you need to install on Windows:

1. [Git for Windows](https://git-scm.com/download/win)
1. [Flutter SDK](https://docs.flutter.dev/get-started/install/windows)
1. [Android Studio](https://developer.android.com/studio)
1. [Visual Studio Code](https://code.visualstudio.com/Download)

Run command:

`flutter doctor`

Here you will get instructions if something is wrong with instructions how to solve if needed

Then you can Google about trouble related to your specific PC configuration

Also many videos exists about Flutter installation, my favorite:

https://www.udemy.com/course/learn-flutter-dart-to-build-ios-android-apps/

## Configure Windows Development Environment

Install Windows Studio Code if you still didn't:

[Visual Studio Code](https://code.visualstudio.com/Download)

Install Flutter Extension in Visual Studio Code:

![image](https://user-images.githubusercontent.com/2854469/217098470-4536f044-c517-48e8-8688-4d265c3dcb7d.png)

Install Material Icon Theme

![image](https://user-images.githubusercontent.com/2854469/217098619-3e4a78b3-9a80-4008-b2da-d9382bae33b7.png)

## How to run app?

Run Simulator from Android Studio or

Connect your phone via USB, also on phone enable developer mode (check on youtube about your phone)

Configuration for app API can be entered in lib\config.dart

You can found example configuration for wdk api in file: lib\config.wdk.dart so just copy into lib\config.dart and change domain to yours

Also you can found example configuration for script api in file: lib\config.script.dart so just copy into lib\config.dart and change domain to yours

![image](https://user-images.githubusercontent.com/2854469/222906868-27467373-aa53-4bd4-abdd-7930c6f276cc.png)

Enter your google maps api keys in:

android\app\src\main\AndroidManifest.xml

![image](https://user-images.githubusercontent.com/2854469/222906815-c60ff2b7-8bf0-4291-869f-712cffb11311.png)

and

ios\Runner\AppDelegate.swift

![image](https://user-images.githubusercontent.com/2854469/222906837-223775ec-5618-4d56-bcef-32b9b9dc561e.png)


run command for debugging mode:

`flutter run --no-sound-null-safety`

command for release mode:

`flutter run --no-sound-null-safety --release`

command to build package for submission on Google Play:

`flutter build appbundle --no-sound-null-safety`

- for this you also need to  generate key, please follow instructions for release

other useful commands:

`flutter packages get`

`flutter clean`

## Generate icons

copy your icons 640x640 png into assets\icon

![image](https://github.com/sandiwinter/RealEstateAppKit/assets/2854469/d9cc41cf-684a-432a-bf0f-0217e29415f0)

`flutter pub get`
`flutter pub run flutter_launcher_icons:main`

also replace splash icons for android in:

android\app\src\main\res\drawable
android\app\src\main\res\drawable-v21



