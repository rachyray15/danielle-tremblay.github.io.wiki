# Danielle's Contribution
## March 6, 2017
* Created wiki page with base content
## March 7, 2017
* Created our plan for success!
## March 8, 2017
* Finished slicer tutorials, memory has been refreshed!
* Downloaded data
* Goal for over the weekend is to compare and select a segmentation method to apply as well as creating a new extension and module
## March 12, 2017
* Created Project module and extension
* Updated plan for success
* Created additional information on K-means (Can be used in our presentation)
* Uploaded CT of before and after application of K-means (Can be used in our presentation)
## March 13, 2017
* Tried to apply the k-means "Simple Filter" from the filters module in slicer but it wasn't working (spent about an hour waiting and trying different things, will ask about this in class tomorrow)
* Added a load data button, when clicked this should prompt the user to load their image. I wasn't able to test this because for some reason everytime I create a module I can't find it in slicer after (Spent a while trying to figure this out, will ask about this in class tomorrow)
## March 16, 2017
* Updated plan for success
* Found 3D slicer code that will allow us to create our own custom user interface, allowing for a more genuine software feel: https://www.slicer.org/wiki/Documentation/Nightly/Developers/Slicelets
* Followed a tutorial that allows you to modify the image pixels, I applied their code to the CT image (Both the image and code can be found in the repository) using different starting intensities and I actually got some pretty great results. Will ask tomorrow if I should keep segmenting or stop here. If not we could apply some of the ikt simple filters before and try the combinations of my code with that.
## March 20, 2017
* Updated plan for success
* Applied code that allows us to access the Simple ITK filters in 3D slicer
## March 21, 2017
* Applied another filter in the module code, when you click "apply" everything works how it should now
## March 23, 2017
* Applied our final filter in the module
* Trying to get a good crop of the image, but have not been successful thus far
* Updated the plan for success

# Rachel's Contribution
## March 7, 2017
* Completed the 'Hello Python Programming Tutorial' from slicer.org
* Downloaded the SpineData from OneDrive
## March 10, 2017
* Completed the 'Hello Python Tutorial using a Laplacian Filtering and Sharpening'
## March 13, 2017
* Created a module that applies a Laplace Filter to the spine data
* Created a testing document for using this filter
## March 16, 2017
* Tested 15-20 filters in the Simple Filters module to determine which simple filters as well as which settings for those filters would be best to add to our code
* Took screenshots of the top 6 best filters that would suit our needs
## March 20, 2017
* Tested all the hole filling filters in the Simple Filters module to determine which one would fill in the bone but keep the vertebrae separate
## March 21, 2017
* Looked into using cropVolume to select only the spine and cut out the ribs
## March 23, 2017
* Started designing the appearance of the Slicelet
## March 24, 2017
* Added Danielle's filter code to the Slicelet
## March 26, 2017
* Fixing the issues with the Slicelet
