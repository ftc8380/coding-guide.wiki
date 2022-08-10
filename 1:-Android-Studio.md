# Android Studio

## What it basically is

Okay, now that you've read Game Manual 0, you know that Android Studio (Java programming) is one of the environments used in FTC to program the robot. And you're in luck, because that's what we're using.

Basically, you'll use the FTC SDK (Software Development Kit) to make a custom Android app that you'll load onto the robot. Yes, the robot is controlled by either an actual Android phone or a Control Hub, which is basically an Android phone in a box. Android apps are written in Java, so that's what we'll be using.

If you're taking the CS pathway, Java is taught in AP Computer Science A (if you're reading this in the future, say hi to Mr. Huszar for me). However, it's easy enough to learn on the internet. Just find your favorite tutorial and have at it - you'll be okay coming from Python or JavaScript or something like that.

## Installing

### Just listen to Game Manual 0

The team will probably provide for you a laptop with Android Studio on it, so you shouldn't have to worry. But if you wanna work on code on another computer, GM0 has already talked about installing Android Studio, so just follow that. There are a few things I'd like to point out, though:

### Custom SDKs

We might use custom versions of the SDK. Instead of [FtcRobotController](https://github.com/FIRST-Tech-Challenge/FtcRobotController), I'll list here some of the custom repositories you can download and set up instead.

### Gradle sync failing?

Additionally, your Gradle sync might fail for some unknown reason, and it's probably going to frustrate you as it did for me. This is usually because you have the wrong version of the Android SDK. You can change it like so:

**File (upper left)** --> **Settings** --> **Appearance & Behavior** --> **System Settings** --> **Android SDK**

Check the box corresponding to, as of 2022, `Android 10.0 (Q)` or API level `29`, and uncheck the one that was checked by default. Click apply and go take a break or keep reading; it usually takes pretty damn long to change SDK versions.
