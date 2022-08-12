## What it basically is

Okay, now that you've read Game Manual 0, you know that Android Studio is one of the environments used in FTC to program the robot. And you're in luck, because that's what we're using.

Basically, you'll use the FTC SDK (Software Development Kit) to make a custom Android app that you'll load onto the robot. Yes, the robot is controlled by either an actual Android phone or a Control Hub, which is basically an Android phone in a box. Android apps are written in Java, so that's what we'll be using.

## Installing Android Studio

If it's not already on your computer, grab the [latest version](https://developer.android.com/studio) and install it. While installing,
- feel free to uncheck Android Virtual Device (we won't need that)
- customize light or dark theme to your liking
- leave everything else as default

## Setting up the code

We might use custom versions of the SDK, instead of the default one provided by FIRST. You'll probably want to go to the [team GitHub](https://github.com/ftc8380). Find and navigate to the latest one - it probably has the year in its name like "2022-2023-robot1".

Then you can click the big green **Code** button in the top right and download a ZIP of the code. Extract it onto your computer in an obvious place, like your desktop.

After that, follow [this](https://gm0.org/en/latest/docs/software/getting-started/using-android-studio.html#opening-the-sdk-on-android-studio) part of GM0: do steps 1-5 under **Opening the SDK on Android Studio** but before **Layout**.

### Gradle sync failing?

Additionally, your Gradle sync might fail for some unknown reason, and it's probably going to frustrate you as it did for me. This is usually because you have the wrong version of the Android SDK. You can change it like so:

**File (upper left)** --> **Settings** --> **Appearance & Behavior** --> **System Settings** --> **Android SDK**

Check the box corresponding to, as of 2022, `Android 10.0 (Q)` or API level `29`, and uncheck the one that was checked by default. Click apply and go take a break or keep reading; it usually takes pretty damn long to change SDK versions.
