

# Wiring a Help file to the default Help Menu Item
## References
http://swiftrien.blogspot.com/2015/06/adding-apple-help-to-os-x-application.html - a blog posted about how to structure the Help book bundle

https://developer.apple.com/library/archive/documentation/Carbon/Conceptual/ProvidingUserAssitAppleHelp/user_help_intro/user_assistance_intro.html - Apple's documentation on adding Help

## Instructions to get a basic HTML file to show up from the Help Menu Item
Note: These instructions are untested, but I think they will work.  I followed something extremely similar last night, and now I get something from the Help Menu Item.  WIP.  Your mileage may vary.  Other disclaimers...  I would like to develop a parameterized script to create the basic folder structure and the info.plist file and files named from the parameters.  Until then!

1. Copy the PlaceSlideShow.help folder at https://github.com/austin183/PlaceSpace/tree/master/PlaceSlideShow/SupportFiles/PlaceSlideShow.help and all its contents to your XCode Project folder under a SupportFiles folder
2. Mac OS may read the .help on the end of the folder and decide to treat it like a .app folder.  You can get into it from the Finder by Right Clicking on it and choosing Show Package Contents from there, you can see the Contents folder
3. Edit the Info.plist file.  If you edit it with XCode, you get a nice interface to edit it
* Edit the Bundle identifier to be your project's bundle identifier + .help
* Edit Bundle Name to match your project's bundle name
* Edit HPDBookAccessPath to be the name of the file at Resources "project.html"
* Edit HPDBookIndexPath to be the name of the file at Resources "project.helpindex"
* Edit HPDBookKBProduct to be "project1"
* Edit HPDBookTitle to be "project Help"
4. Edit the Info.plist for your root project
* Add Help Book directory name as the name of your folder "project.help"
* Add Help Book identifier as "project Help"
5. Add the project.help folder to your XCode Project
* In XCode, Right Click on the Root item in the Project Navigator -> Add Files to "project"
* Choose the project.help folder, check Copty items if needed and choose Create folder references, choose root project as target
6. Also while on the root project in the Project Navigator, you can see the settings for the project.  Go to the Build Phases section
* Expand Copy Bundle Resources
* Click the plus, and choose to add the project.help item from your project

If everything is good, you should now be able to start up your app, Click the Help Menu Item, and get a Help page in a new window.  Good luck!!