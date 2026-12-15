# CS-360 Weight Tracker

**Jesse Carles | Southern New Hampshire University | CS-360: Mobile Architecture & Programming**

## Project Overview

Weight Tracker is an Android application I developed to help people record their weight, review their history, and work toward a personal goal. It supports account creation and sign-in, dated weight entries in pounds or kilograms, editing and deleting records, and goals for losing, gaining, or maintaining weight. Users can also opt in to an SMS notification when they reach a goal. Account information, weight records, goals, and notification preferences are stored locally using SQLite.

## Project Three Artifact

[Download the completed Android Studio project ZIP](CS360_Project_Three_WeightTracker.zip)

This ZIP contains the Java source code, XML screen layouts, Gradle project files, and a compiled debug APK (`app-debug.apk`). It is the completed application code and design artifact for CS-360 Project Three, building on the screens designed in Project Two.

## Portfolio Reflection

### 1. What were the requirements and goals, and whose needs did the app address?

My goal was to make weight tracking straightforward without adding features people may not need. Someone using the app should be able to create an account, record a weigh-in, see earlier measurements, correct a mistake, and set a realistic weight goal. I wanted to support people trying to lose, gain, or maintain weight. Optional goal alerts provide feedback without making notifications a requirement for using the app.

### 2. Which screens and features supported a user-centered design? Why was the design successful?

I developed five main screens: account sign-in and creation, a dashboard with weight history, add or edit weight, set a goal, and SMS notification settings. I used a consistent teal-and-white design, readable labels, and clearly identified actions so users could find features without complicated navigation. Date selection, weight units, input validation, and confirmation before deletion help reduce mistakes. The dashboard makes a person's latest weight, goal, and past entries easy to review.

### 3. How did I approach coding, and how will I use those strategies in the future?

I worked from the screen designs developed earlier in the course and connected them to the application logic in Java. I kept SQLite operations in a separate `WeightDatabaseHelper` class and used `MainActivity` to handle navigation and user interactions. I built and tested account access, weight records, goals, and SMS settings as related but separate functions. In future projects, I plan to keep breaking complex requirements into smaller features and separating data storage from the interface wherever possible.

### 4. How did I test functionality, and what did testing reveal?

Testing taught me that a successful compilation does not prove the application works for a user. I ran Weight Tracker in an Android emulator, created an account, added weight entries, edited and deleted records, and signed out and back in to confirm the information persisted. I also set a goal and observed the goal-reached message and an outgoing SMS in the emulator. Those tests showed that the screens, database, and notification logic worked together. Before any public release, I would test more devices and operating-system versions, including the path where SMS permission is denied.

### 5. Where did I have to adapt or innovate to overcome a challenge?

One challenge was getting the login screen to display properly in the running emulator rather than relying only on how the layout appeared while editing it. I adjusted the XML layout, ran the application again, and checked the actual screen. I also corrected a Java button-method error that initially prevented a successful build. Working through these issues reinforced my habit of using the error messages and the live app to identify what needs to change instead of guessing.

### 6. Which part of the application best demonstrates my skills and experience?

I am particularly proud of integrating the weight-history dashboard with persistent SQLite records. A user can add a measurement, change it, remove it, or sign out and return without losing the saved information. Connecting that data to goal progress and an optional SMS notification helped me bring several parts of Android development together. This project demonstrates my progress in Java programming, database operations, interface design, and end-to-end testing.

## Future Improvements

I would like to explore a secure way for users to back up or transfer their weight history when changing phones. The current version stores information locally and is a classroom project, not a published Google Play application.
