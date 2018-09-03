### What does the PlaceGenerator do?
The PlaceGenerator takes the tile placement CSV file and renders it to a 1001 x 1001 image, pixel per pixel in memory.  When it has processed enough tile placements, it outputs the image in memory to a PNG file.  By default, it will create around 10000 images, but there is a command line option to make it produce more images.  The more images produced, the more hard disk space is used, and the longer the time to run the command.

### Why do I need it?
The CSV file is much smaller than the set of PNG files, which makes it easier to archive and for others to download.  The PNG files are currently required to make the PlaceSlideshow viewer work.  As an alternative, you could download the PNG files from https://archive.org/details/PLACE-SNAPSHOTS, either by torrent or by straight download.  The results will not be as clean, but that route would not require any command lines or java run times.

### How do I use it?
If you run

`java -jar PlaceGenerator.jar`

the program will show you the flags that can be set when running the program.

A full example of the command if you wanted to get about 30000 frames and put them in a folder called "PlaceTimelapse":

`java -jar PlaceGenerator.jar -i ccTiles.csv -o PlaceTimelapse -t 30000`
