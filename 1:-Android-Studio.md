## What it basically is

Okay, now that you've read Game Manual 0, you know that Android Studio is one of the environments used in FTC to program the robot. And you're in luck, because that's what we're using.

Basically, you'll use the FTC SDK (Software Development Kit) to make a custom Android app that you'll load onto the robot. Yes, the robot is controlled by either an actual Android phone or a Control Hub, which is basically an Android phone in a box. Android apps are written in Java, so that's what we'll be using.

## Installing Git

Git is a software that does version tracking. It'll be necessary so we can get code onto and off of both your computer and the team laptop(s) via GitHub, the website you're on. There will be a whole guide page on Git, but for now:

Open up a terminal or command prompt window and type `git`, then enter. If you see something like "command not found", you will need to install Git.
Do so from [this website](https://git-scm.com/downloads) and run the installer, making sure to use default settings for everything.

## Installing Android Studio

If it's not already on your computer, grab the [latest version](https://developer.android.com/studio) and install it. While installing,
- feel free to uncheck Android Virtual Device (we won't need that)
- customize light or dark theme to your liking
- leave everything else as default

## Setting up the code

**Be sure to use the team's codebase, not the one that GM0 links you to**

We might use custom versions of the SDK, instead of the default one provided by FIRST. You'll probably want to go to the [team GitHub](https://github.com/ftc8380). Find and navigate to the latest one - it probably has the year in its name like "2022-2023-robot1".

Then go into the small "Welcome to Android Studio" screen and click the **Get from VCS** button. Leave version control as Git but enter the GitHub link of our code: something like `https://github.com/2022-2023-robot1`. Then click Clone.

Then click OK and wait as Android imports your new project.

### Gradle sync

Then, take a break and pay attention to the bottom part of your newly-opened Android Studio window. You should see something about a "Gradle Sync". Just wait for it to execute - hopefully it succeeds.

On first install, your Gradle sync might fail for some unknown reason, and it's probably going to frustrate you as it did for me. This is usually because you have the wrong version of the Android SDK. You can change it like so:

**File (upper left)** --> **Settings** --> **Appearance & Behavior** --> **System Settings** --> **Android SDK**

Check the box corresponding to, as of 2022, `Android 10.0 (Q)` or API level `29`, and uncheck the one that was checked by default. Click apply and go take a break or keep reading; it usually takes pretty damn long to change SDK versions.
