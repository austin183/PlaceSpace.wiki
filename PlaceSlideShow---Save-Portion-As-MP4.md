### Save Portion as MP4
Saving a MP4 comes with several options:
* StartIndex - Which image index to start the GIF with
* StopIndex - Which image index to stop the GIF with (approximate)
* Skip Frames(1) - Number of frames to skip to keep the GIF down to 200 frames.  This is to prevent the app from looking like it has frozen up when it is stitching together large numbers of frames.
* Top Left x and y - The origin from the top left corner for the first point of the MP4 image set
* Width and Height - How much of the image should be saved
* Scale - How much bigger or smaller should the GIF be compared to the original box.

The options will auto populate using info from the Main Viewer other than the Start and Stop Indexes to make it easier to get "What you see is what you get" results for the GIFs, although I have some work to do to get live feedback.

1 - Since live feedback works, I made the skipFrames option editable. There is a warning that displays when the skipFrames option would allow more than 200 frames to be exported.  The memory used during the save process continues to climb with the number of frames that have been exported.  600 frames result in a memory usage of about 300MB for me locally, and about 1GB when exporting 3000 frames.  My Mac Mini with 8GB of RAM was up to exporting 1500 frames without locking up from memory issues.

Here is a list of number of frames generated and the time/memory usage at that point
400 frames - 270MB
600 frames - 320MB
700 frames - 4:24 min
1000 frames - 6:09 min - 420MB
1500 frames - 9:15 min - 581MB
2100 frames - 13 min - 784MB
3000 frames - 18:45 min - 1.03GB
5000 frames - 31 min - 1.78GB
5750 frames - 35 min - 2.0GB
7000 frames - 43 min - 2.53GB
10000 frames - 1hr 1 min - 3.4GB
11000 frames - 1 hr 12 min - 3.98GB

This bumped the 8GB machine's memory usage into the yellow.  