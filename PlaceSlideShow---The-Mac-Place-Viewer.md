### Main Window
If you are starting up the PlaceSlideShow for the first time, it will ask you to open the folder with your place images, or any folder full of png files, specifically.  Once your select your folder, the viewer opens and displays the first image it finds from the folder.

User Interactions
Start/Stop Slideshow button (or press spacebar) - Show the images like a movie, moving along at the frames per second according to the position of the FPS Slider next to the button.  

FPS Slider - Frames per second to cycle through the images.  The slider goes from -200, to play the frames backwards, to 200.  The further from 0 (center), the faster the images will cycle.  The higher the number, the more disk, memory, and processing resources used.

Image Slider - Below the Slideshow interface.  Drag the slider button to see a live progression of the timeline of pictures.  Click a specific place to go to a specific image in the timeline.  The Left and Right keys will move the slider one image to the left or right.

Info in the upper right is to show current placement. The Info, from the very top to the bottom:
FPS - Changes with the FPS slider to show the frames per seconds at which the slideshow will move
Current Image Index - Changes with the Image Slider to show the current image index in the set
Total Image Count - All the images the application sees in the selected folder
origin:X - The first pixel of the image that is viewable from the left side of the viewer window (0 is leftmost)
origin:Y - The first pixel of the image that is viewable from the top of the viewer window (0 is topmost)
width - The width in pixels of the image that is viewable from left to right in the viewer window
height - The height in pixels of the image that is viewable from top to bottom in the viewer window
scale - The factor which the image is magnified (less that 1 is zoomed out of the original, greater than 1 is zoomed into the original)

### Menu Items
File Menu
* Open - Open a folder to view images from
* Close - Closes the Main window.  Kind of an app breaker right now, because there is not a way to reopen the window.  Whoops.
* Save Portion as GIF - Opens the Save Portion as GIF window.  That window will eventually have its own page, but in short, it takes the currently viewable area of the image and gives options to turn it into a GIF.
* Open this Image in Preview - Opens the currently shown image as a file in Preview.  Please be careful. Editing the photo in Preview before duplicating it elsewhere will alter the source image.  This option was added because it was a workaround to get dimensions for saving portions as GIFs.

Edit Menu
I should remove this

View Menu
* Show Tab bar - Doesn't do anything other than taking up space that the top of the window
* Next (right key) - go to next image
* Previous (left key) - go to previous image
* Slideshow (spacebar) - Start/Stop slideshow
* Zoom out (down key) - Zooms out by .1
* Zoom in (up key) - Zooms in by .1
* Move Up - Scroll the image up by 10 pixels
* Move Down - Scroll the image down by 10 pixels
* Move Left - Scroll the image left by 10 pixels
* Move Right - Scroll the image right by 10 pixels

Window
* Typical Mac Window options

Help
* Nothing