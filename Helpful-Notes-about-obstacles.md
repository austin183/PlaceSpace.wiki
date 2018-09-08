# Wiring a Help file to the default Help Menu Item
## References
http://swiftrien.blogspot.com/2015/06/adding-apple-help-to-os-x-application.html - a blog posted about how to structure the Help book bundle

https://developer.apple.com/library/archive/documentation/Carbon/Conceptual/ProvidingUserAssitAppleHelp/user_help_intro/user_assistance_intro.html - Apple's documentation on adding Help

## Instructions to get a basic HTML file to show up from the Help Menu Item
Note: These instructions are untested, but I think they will work.  I would like to develop a parameterized script to create the basic folder structure and the info.plist file and files named from the parameters.  Until then!

1. Copy the PlaceSlideShow.help folder at https://github.com/austin183/PlaceSpace/tree/master/PlaceSlideShow/SupportFiles/PlaceSlideShow.help and all its contents to your XCode Project
2. Mac OS may read the .help on the end of the folder and decide to treat it like a .app folder.  You can get into it from the Finder by Right Clicking on it and choosing Show Package Contents from there, you can see the Contents folder
3. Edit the Info.plist file.  If you edit it with XCode, you get a nice interface to edit it
* Edit the Bundle identifier to be your project's bundle identifier + .help
* Edit Bundle Name to match your project's bundle name
* Edit HPDBookAccessPath to be the name of the file at Resources "project.html"
* Edit HPDBookIndexPath to be the name of the file at Resources "project.helpindex"
* Edit HPDBookKBProduct to be "project1"
* Edit HPDBookTitle to be "project Help"
