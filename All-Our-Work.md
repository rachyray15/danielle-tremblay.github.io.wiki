# Details of Our Work
## K-Means
* Aims to partition n-observations into k-clusters
* Good for medical imaging because this allows for the distinction of different tissues, in our case we can differentiate spinal bone from different soft tissues

Original Image

![Original Image](https://github.com/danielle-tremblay/CISC472/blob/master/tibia.png)

Image with K-means

![K-Means Image](https://github.com/danielle-tremblay/CISC472/blob/master/tibia-kmeans%20copy.png)
## Filters
### Binary Thresholding
Binary thresholding will give pixels a 1 or 0 value depending on threshold set. This filter could be useful in determining the edge of bones but due to the inside of the bones having a variety of pixel values it would be hard to apply to get a nice image.

![Binary Thresholding](https://github.com/rachyray15/danielle-tremblay.github.io/blob/master/Binary%20Thresholding.png)
### Laplacian Sharpening
Laplacian sharpening should sharpen the image. It does not appear to do much as the image is already pretty sharp however, this could be useful for cases where the bone edge is blurry and it will give a better segmentation.

![Laplacian Sharpening](https://github.com/rachyray15/danielle-tremblay.github.io/blob/master/Laplacian%20Sharpening.png)
### Multiple Otsu Thresholding
Multiple otsu thresholding uses different number of thresholds to classify pixels. We used 3 threshold bins to classify pixels. The bones are white, the organs are dark grey and the tissue is light grey. This is useful to be able to separate the bones from the rest of the stuff.

![Multiple Otsu Thresholding](https://github.com/rachyray15/danielle-tremblay.github.io/blob/master/Multiple%20Otsu%20Threshold.png)
### Otsu Thresholding
Otsu thresholding only uses 2 thresholds to classify pixels. In this case the organs are classified as grey and everything else is white. Not very useful as the part needed, the spine, is removed.

![Otsu Thresholding](https://github.com/rachyray15/danielle-tremblay.github.io/blob/master/Otsu%20Thresholding.png)
### Noise Image Filtering
Noise image filtering removes all the noise and clearly shows the edges of the image in white. Good for edge detection and for giving the inside of the bones the same value.

![Noise Image Filtering](https://github.com/rachyray15/danielle-tremblay.github.io/blob/master/Noise%20Image.png)
### Shot Noise Image Filtering
Shot noise image filtering gives results similar to multiple otsu thresholding (M.O.T.) as the pixels are separated into 3 categories. In this case, the bones are white and the tissue and organs are grey or black. This filter also does a fairly good job of filling in the bones compared to M.O.T. However, M.O.T. has better separation between the vertebrae. 

![Shot Noise Image Filtering](https://github.com/rachyray15/danielle-tremblay.github.io/blob/master/Shot%20Noise.png)
### Voting Binary Hole Filling
Voting binary hole filling fills in the gaps in the bones and between the bones. This filter was combined with multiple otsu thresholding to test how well it performed. It does a fairly good job of filling in the holes however, the higher the radius the more is fills in gaps between bones. Ideally each vertebrae should be seen separately. 

![Voting Binary Hole Filling](https://github.com/rachyray15/danielle-tremblay.github.io/blob/master/Voting%20Binary%20Hole%20Filling.png)
### Editing Volume Pixel Array
Accessed the array to modify pixel intensities using code to try to get a better image.
Tried to modify the image 3 times using different values

![Editing Pixel Array 1](https://github.com/danielle-tremblay/CISC472/blob/master/Screen%20Shot%202017-03-16%20at%2010.03.36%20PM.png)

![Editing Pixel Array 2](https://github.com/danielle-tremblay/CISC472/blob/master/Screen%20Shot%202017-03-16%20at%2010.05.56%20PM.png)

![Editing Pixel Array 3](https://github.com/danielle-tremblay/CISC472/blob/master/Screen%20Shot%202017-03-16%20at%2010.09.05%20PM.png)

We decided this was not the route we wanted to segment the spines as the image modification was very limiting without giving good results. 
### Combining Filters

Laplacian Sharpening combined with Shot Noise Image Filter 

![Combining Filters 1](https://github.com/danielle-tremblay/CISC472/blob/master/Screen%20Shot%202017-03-20%20at%2010.00.50%20PM.png)

Shot Noise Image Filter combined with Otsu Multiple Threshold Filter and Voting Binary Hole Filling

![Combining Filters 2](https://github.com/danielle-tremblay/CISC472/blob/master/Screen%20Shot%202017-03-23%20at%204.52.27%20PM.png)

So far we decided that the Shot Noise Image Filter combined with Otsu Multiple Threshold Filter and Voting Binary Hole Filling is the best combined filter as there is enough separation between each vertebrae, a good amount of hole filling and good contrast between the white bones and grey background (composed of tissue and organs)
## Croping
To be added...

## Slicelet
Gave our slicelet a conventional wide screen view so that the main view was the 3D view with the option of seeing the other 3 coloured views. 
We wanted to keep it very simple so there is only an Add Data, Select Input and Apply button. The filters and the filter settings are set inside of the slicelet code. The user will not have access through the slicelet to change these configurations. We believe this will be most useful as a user will simply have to select data and apply segmentation to quickly get desired results.

![Slicelet 1](https://github.com/rachyray15/danielle-tremblay.github.io/blob/master/Screen%20Shot%202017-03-30%20at%2010.50.16%20AM.png)

