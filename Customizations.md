## Code Structure

![image](https://user-images.githubusercontent.com/2854469/217092505-067074dd-6d4d-4acf-9b18-094b1c4f62e2.png)

This is standard code structure in Flutter, so all source code is inside lib folder

* helpers - helper functions
* models - data models / classes
* providers - data repositories and http requests methods to communicate with API
* screens - App Screens
* sections - Larger Sections for Screens
* widgets - Reusable or Larger App widgets

## Colors

![image](https://user-images.githubusercontent.com/2854469/217093480-c2046a4e-4c01-4af6-8d42-d0f778f026e5.png)

## Configuration Class

![image](https://user-images.githubusercontent.com/2854469/217093579-7663d007-dcf9-4730-a98d-84de200dbdf5.png)

## Icons / Images / Markers

![image](https://user-images.githubusercontent.com/2854469/217093884-8704d71d-0e22-48e7-b9b0-f3fba3fee2dc.png)

### Generate icons

copy your icons 640x640 png into assets\icon

![image](https://github.com/sandiwinter/RealEstateAppKit/assets/2854469/d9cc41cf-684a-432a-bf0f-0217e29415f0)

Run commands:

`flutter pub get`

`flutter pub run flutter_launcher_icons:main`

also replace splash icons for android in:

android\app\src\main\res\drawable
android\app\src\main\res\drawable-v21

## Where to Learn Flutter and Dart?

If you are not familiar with Flutter, we strongly recommend to take some Course, there are many available on YouTube, Udemy and other places.

My favorite is this one: https://www.udemy.com/course/learn-flutter-dart-to-build-ios-android-apps/