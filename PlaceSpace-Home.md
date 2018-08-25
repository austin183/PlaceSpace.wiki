Welcome to the PlaceSpace wiki!

I had a great time participating in r/place.  I didn't really do anything special during the event.  I think I maintained the rainbow and the skyrim logo.  When it ended, I wanted to see it front to back and take snippets I liked about it.  I couldn't find any free software that worked how I wanted. Years later I made the PlaceSlideshow to show me the png's I downloaded from https://archive.org/details/PLACE-SNAPSHOTS with a timeline slider so I could see any point at an instant and a slideshow feature with a fps throttle slider.  It worked pretty well, but there were splotches in the source pictures.  They start a ways into the event, and there are places where frames were dropped, or came in all black, or froze for periods of time.

So I googled it, and I found out there was a big CSV file with all the timestamped tile placements, although the links to googlapi failed me.  So I had to resort to downloading it from somewhere.  It was 500MB, which was much smaller than the 5.5GB file for PLACE-SNAPSHOTS, but it was still pretty big.

I sorted it by timestamp and chopped out the columns unrelated to building the timeline of pictures, so now I have all the place data in a 65MB file.  I put it on google drive at https://drive.google.com/open?id=1-vlJyLS_F0e6sDtLHGPYbHOoG5CaXRgU 

The PlaceGenerator is meant to be used to extract PNG files from the CSV file.  The user can specify how many frames of the place timeline they want to generate and a directory to dump all the PNG files.  On my MacBookPro with a 4th gen i7 that runs advertised as 2.2Ghz has so far taken an hour and a half to unpack 2/3s of the files on the first run through.  I may go back and implement this in Swift, but I wanted to get a cross platform solution done in a language I already know first so anyone can generate the source as they like.  Also the java implementation is command line only.  It made it easier to report feedback for the process since there was no multithreaded UI to consider.  A Jar of the project can be downloaded here: https://drive.google.com/open?id=1Xnqg3lpI45ssu13irBNX_u8aHwX91Ebd

An example usage would be: 

`User> java -jar PlaceGenerator.jar -i ccTiles.csv -o testFolder -t 20000`

I wasn't the first person to do all this I found out, but it's done now anyway.  I found a comment at https://www.reddit.com/r/place/comments/65x14m/place_time_lapse_and_data_from_start_to_finish/ indicating someone has already done what I did in python.  It is a fun exercise if not an original one.