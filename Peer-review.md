We are reviewing [Health Reporter Part 3 (Android)](https://github.com/RainVagel/Health-Reporter-Android) application as a peer project.

# Code review

## Code quality

Overall, the code is well written and follows object-oriented programming patterns and Java coding conventions. We did not find any major flaws in the code, however, we do have some suggestions.

* There was a lot of code that had been commented out. While commenting your code is usually a good thing, leaving old, not used code in there as comments can make the files bloated and hard to read. Besides, the old versions exist in the versioning system anyway, so they don't have to be held in comments.
* Some test files seem to be redundant - all of the code that runs the tests had been commented out.
* There exist classes InsertGroupActivity and InsertGroupActivity2 - the second is not a good name for a class. InsertGroupActivity2 should be renamed to something more descriptive.
* We found some instances where variables had been declared, but were never used.
* A lot of the logging messages were in Estonian, while comments and variable were in English. It would be better to stick to one language.

## Bugs and UX

As far as viewing tests, the UI works pretty well and is fast, but adding test results has some issues.

* When using the search functionality, you have to press "Back" twice to get away from the search results screen.
* Having the "+" button always visible is a bit confusing. When the user in the "GROUPS" tab, he/she expects it to add a group, but still adds a user. Maybe it should be hidden in the groups tab?
* When you press the "+" button, it should probably say something like "Choose group to add the user to". Right now, it is confusing, when you press the add button and instead of a form, a list of groups pops up with no directions on what you have to do next.
* When updating a test result, the value is always 0 at the start. It should probably be at the previous value.
* Sometimes, when updating a test result, the update would not get saved and the user gets no error messages about why it didn't save anything.
* When updating test results, we could not figure out a way to get out of the tests view. The only way to it was pressing the back button, but that cycled through all the edits we had done. So when we had edited 5 tests, we had to press back 6 times. This is definitely not an acceptable behavior.

# Installation test

We have tried installing and running the app using two different approaches.

## Cloning the code and running the app with Android Studio

1. Downloaded and installed the latest version of [Android Studio](https://developer.android.com/studio/index.html).
2. Cloned the code from master branch and imported it as a gradle project in Android Studio.
3. Got "Failed to find Build Tools revision 24.0.2" error. To solve it, installed the necessary tools.
4. Created an Android Virtual Device (Nexus 5) with SDK version 24.
5. Built and run the app. Everything worked without any problems.

## Installing an apk

1. Downloaded the [release](https://www.dropbox.com/s/4icw7oj3lelbj0t/Health_Reporter_1-2.zip?dl=0).
2. Extracted the .zip archive.
3. Navigated to the folder where the extracted files are.
4. Ensured that the connected device is listed after the `adb devices` command has been executed in the Windows command prompt.
5. Executed the `adb install app-debug.apk` command.
6. Got "Failure [INSTALL_FAILED_OLDER_SDK]" error. Tried the same with several newer devices, still had the same problem. Finally opened the module build.gradle file and found what the minimum SDK version is. Installed the apk to the AVD with SDK version 24.
7. After "Success" message has been shown, found the app from the menu and run it.

**Verdict**: it would be nice if somewhere in the wiki or in the README the minimum SDK version for an Android device was mentioned.

# Acceptance test

The majority of the features that are supposed to work in the latest release do indeed work. However, there is one inconsistency between the requirements and the actual behaviour that does not seem to be listed in the issue tracker nor release notes.

## Verified

We have verified that the following functional requirements correspond to the functionalities supported in the latest release (with constraints listed in parentheses):

**Requirements related to clients**

1. User has to be able to add a new client (right now only one client can be added).
2. User has to be able to edit a client.
3. User has to be able to search for clients.
4. User has to be able to view clients' list.
5. User has to be able to order the clients' list.

**Requirements related to client groups**

1. User has to be able to create a new client group (currently you can not select clients to be added to the group).
2. User has to be able to search for client groups.

**Requirements related to test results**

1. User has to be able to view test results.

## Could not verify

We could not, however, verify that the following requirement is implemented as supposed to:

**Requirements related to test results**

1. User has to be able to change test results.

According to the project's [use case page for tests](https://github.com/RainVagel/Health-Reporter-Android/wiki/Tests), release notes for [second](https://github.com/RainVagel/Health-Reporter-Android/wiki/Release-Notes1) and [third](https://github.com/RainVagel/Health-Reporter-Android/wiki/Release-Notes2) iteration, and issues in the issue tracker, changing test results is considered to be implemented fully. However, it still has several bugs. Please refer to the last 3 [bugs](https://github.com/health-reporter/health-reporter/wiki/Peer-review#bugs-and-ux) we have found while reviewing your code to get more information on the bugs.