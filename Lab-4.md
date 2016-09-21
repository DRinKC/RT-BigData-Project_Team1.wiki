## Object Detection and Tracking of Bacteria

In this tutorial, we are asked to alter the existing object detection program so that it can detect and track objects with annotation for a use case related to our project. We chose a bacteria video, to test out the ability to detect and track bacteria cells. When it finds a match, it changes the title in the bottom window from "Matches" to "Matches - Found Bacteria". A text box also appears with "Bacteria". Note: the styling is purely for testing out the ability to change text box color, font color, font style, size, orientation, etc. and NOT on taste!

After iterations of testing, we have discovered that the program poorly tracks individual or small groups of cells while performing a bit better with larger images to match, which is probably due to both the method of tracking and detection of objects and the resolution of the video. To better implement a more robust program for our project, we plan to improve both the algorithm used to detect what exactly is a cell or cell cluster based more on color (a salient feature in our videos) or on a better video (such as one with yeast cells vs bacteria cells). Overall, this is a small, but useful step in establishing the ability to detect cells in microscopy videos, which can ultimately be developed for real-time analysis.

Sample output below:

[[https://github.com/DRinKC/RT-BigData-Project_Team1/blob/master/Tutorial4/sampleOutput.jpg]]