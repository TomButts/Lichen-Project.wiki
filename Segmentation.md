The segmentation tool is based on the OpenCV interactive grab cut [example](http://docs.opencv.org/3.1.0/d8/d83/tutorial_py_grabcut.html). 

The tool has been adapted to run on a folder of images rather than a single images making the segmentation process quicker.

The command to run the tool is:

`python interactive_crop.py <foldername>`

The tool will initially display comprehensive usage instructions. This adaptation of the tool allows a user
to segment an image then press 's' to save the segmented image. By pressing 'd' the user can move onto the next image in the folder. Combining this with reset, 'r', the user is able to save multiple segmented images from the same source image. This can be useful in cases where multiple relevant objects exist in one image. 

The segmentation tool is usually used with the image processing feature extractor in order to improve the quality of features. Image segmentation is not necessary for `inception-resnet-v2` extraction.