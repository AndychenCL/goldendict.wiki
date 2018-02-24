Early Access Builds for Mac OS X
Abs62 edited this page on Dec 10, 2017 · 24 revisions
 Pages 10
Home
Dictionary management
Early Access Builds for Linux Portable
Early Access Builds for Mac OS X
Early Access Builds for Windows
Manual
Parameters adjusted via config file
Quick Introduction
Supported Dictionary Formats
Useful Shortcuts
Clone this wiki locally

https://github.com/goldendict/goldendict.wiki.git
 Clone in Desktop
DISCLAIMER: The builds listed on this page are EARLY ACCESS or RELEASE CANDIDATE builds, not the final releases.
Please file all the found issues in the official GoldenDict issue tracking page, or submit a pull request if you have a fix available.

General questions should be asked on the official GoldenDict forum.

1.5.0-RC2-209-gfe9312e
Date: 10 December 2017

[Download 64-bit Intel version (Qt 5.8.0, no 32-bit Intel support, no PPC support, OS X 10.12 Sierra or later recommended)](https://sourceforge.net/projects/goldendict/files/early%20access%20builds/MacOS/GoldenDict-1.5.0-RC2-209-gfe9312e%28Qt_580%29.dmg/download)

This is a FULL distribution of Goldendict, with all required files, libraries and localizations. Includes QT 5.6.3 or 5.8.0 libs.

Detailed lists of changes is here.

Most interesting changes (since the previous EA build):

Update libao library to version 1.2.2
Remove item from Favorites if one already exist while click on star button in main window
Fix "Add to Favorites" icon changing
Append "Add to favorites" action to tabs context menu
DSL: Write information about orphan strings to log file while indexing
Add config file parameter to limit headwords number to expand multi-word headwords while indexing (issie #914)
Change "Add to Favorites" icon if headword is already presented in Favorites
Stardict(html): Add partial support for "audio" tag
GLS: Add partial support for "audio" tag
Speeding-up CSS parsing for big one-line ones
Update .css parsing for rules isolation
Update help system
Lupdate all translations, update Russian translation
Update Italian translation by Daniele Di Pisa