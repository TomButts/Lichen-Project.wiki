By calling `tranform.py` a user can augment a set of images or rescale the images in a folder to all be within a maximum set of dimensions. 

Image augmentation creates copies of images with slightly transformed features. The slight transformations maintain the key characteristics of the object of an image. Features extracted from augmented images will be equivalent to a similar but different image. Augmentation can help boost the volume of images which can improve the precision of classifiers in later stages of the classification process.

Rescaling allows dimension constraints to be applied to a folder of images. Large images can often significantly increase feature extraction times. Use of the rescaling tool is advised if images do not need to be large.

### Augmentation Mode

In order to use the tool in augmentation mode call the script with the `-a` option. In augmentation mode two arguments need to be parsed. The first argument must be the full path to the folder of images to augment. The second argument is the number of augmented copies to create. For example:

`python transform.py -a '/path/to/my/images/' 3`

This would create 3 augmented copies of each image in the folder. The augmented copies are stored in a directory called `output` which will be stored within the target image folder. In the example case the path to the output directory containing augmented images would be: `/path/to/my/images/output/`.

The augmentation techniques applied by the tool are as follows:

* mirroring - Approximately 50% of images are mirrored.
* rotation - Images are randomly rotated 90, 180 or 270 degrees. This operation includes any required cropping.
* rescaling - Images are randomly rescaled using a scale factor somewhere within the range of 0.75 to 1.25.
### Rescaling Mode

In order to use the tool in augmentation mode call the script with the `-r` option. The argument is the folder containing images. The default maximum dimension is 800. This can be edited in `/transformation/rescale.py`. 


