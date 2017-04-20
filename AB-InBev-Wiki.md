## Smart Cooler Wiki
This page will store general project information - project scope, timeline, any other relevant background

***

## Timeline
The latest snapshot of the project Gantt chart can be found [here](https://instagantt.com/shared/58e28121013bd78f3b79f86c/latest). 
Email Jenn with any questions about timelines.

***

## Project Background
Project Dates: April 7 - June 5

1. Software to be integrated for testing between May 10 - May 15  
1. System tests and adjustments May 11 - May 22
1. Availability for final iterations May 22 - June 5

Responsibilities: 
Developing Imaging Software that will perform the following functions:

* Camera Control and Capture - selecting one or its twelve cameras at a time and capture an image frame from its video stream.  

* Undistort Images - create one custom module of the software that can undistort the fisheye-curved image from each camera to create a spatially-corrected image in 2D Cartesian space.  

* Image Stitching - the software will be able to stitch all twelve images from each shelf into one spatially-correct image of a whole shelf. This image may be stored as a 4-dimensional image to preserve the widely-overlapping edges of each shelf’s twelve cameras. Overlapping spaces are spatially collated to identify which images share a common product.  

* Image Searching - The next phase of the machine vision process is the detection of bottle caps, can lips, and cases.  This involves many steps of image processing to remove artifacts and may confuse the image search process.  The centroids of each detected area are recorded to create maps of each shelf.  The shapes and locations of the detected spaces are passed to the image parsing module.  This process should return minimal false positives and zero false negatives.  

* Image Parsing - the module will contain an image parser that uses the image search data to parse the spatially-correct image of a whole shelf into a collection of separate sub-images, each containing one product and its associated metadata. 

* Image classification - create a classifier module that will rely on the parsed images to distinguish between different brands of bottles, lips of cans, and cases of beer. The classifier will be able to run each parsed image to match the contents of each with a known product. The classifier returns both a type (brand) and a confidence level (0.0 to 1.0).  We will be aiming for a confidence polarity of 80% or higher.  

* Shelf Map - the imaging software will be able to provide a geographical map for each product – containing the classified product name, classifier confidence, and location 

