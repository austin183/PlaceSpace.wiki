[My documented struggles](https://github.com/austin183/PlaceSpace/wiki/Helpful-Notes-about-obstacles)

### General resources and links
google.com - Googling names of classes and libraries from sample code provided clues on how to change things I had found to things I needed

stackoverflow.com - Stackoverflow provided lots of hints and source code that I could jury rig into working for my use cases

https://developer.apple.com/documentation - Although I found it often too cryptic to use on its own, it was full of excellent terms to google for further research

https://gist.githubusercontent.com/JaleelNazir/ce17ac24ec99636a230b3de8a98d7000/raw/365bf085af2912e1c57e96261e9e8cb561445d6d/MovieWriter.swift - where I got the basic mp4 writer code

https://www.raywenderlich.com/ - Where I found my first mac app building tutorial: https://www.raywenderlich.com/731-macos-development-for-beginners-part-1

Between http://swiftrien.blogspot.com/2015/06/adding-apple-help-to-os-x-application.html and https://developer.apple.com/library/archive/documentation/Carbon/Conceptual/ProvidingUserAssitAppleHelp/user_help_intro/user_assistance_intro.html#//apple_ref/doc/uid/TP30000903-CH204-CHDIDJFE , I was able to figure out how to wire an html page to my Help Menu link.  

I was able to stand up a virtual Mac on my Mac after downloading but quitting out of the Install macOs High Sierra option from the Mac App Store.  Then I followed instructions here: https://superuser.com/questions/1351460/how-can-i-install-a-macos-high-sierra-vm-guest-under-virtualbox-on-a-mac-host/1351461#1351461 minus the part where it says to add extra stuff for Virtual Box at the command line.  The bash script at the end of the article helped me get the Installer into a bootable iso.cdr image after I copy pasted it to a .sh file and did a chmod 777 on it.