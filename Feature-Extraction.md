The feature extraction tool exposes two different types of feature extraction. The first uses the inception-resnet network as an extractor. The second extractor allows GLCM, ORB and K-means cluster techniques to be used. To run the extraction tool run the extract file using python with -e as an option and the name of a configuration file in the `/feature-extraction/configs/` folder. The configuration files are python files however the file name argument should not include `.py`. For example:

`python extract -e example_inception`

Configuration files specify the input and output locations of the process and the necessary extraction settings. Configuration files are simply python files containing a dictionary of settings.

Example configuration files for the inception and image processing extractors can be found in the `feature-extraction/configs/` folder. 

### Inception Config Files

Inception files only require the basic extraction information:
* `images_directory` - The directory containing the images that features will be extracted from.
* `labels_path` - The path to the labels file that details each image's class.
* `extractor` - The name of the extraction approach to apply. In this case 'inception-resnet-v2'.
* `parser` - The name of the parser to use to parse the labels file. Currently 'csv' and 'mat' available.
* `output_directory` - The directory where the feature set csv will be saved.
* `file_name` - The output csv file name.

To add a new extractor to the project create a folder named after the extraction approach in `/feature-extraction/extractors`. Then create a file called `feature_extractor.py` within this folder. This file should contain your feature extraction function `feature_extractor()` which takes a path to an image, processes the image and returns an array of features for the image.

Adding a parser works in a similar way. Add a folder named after the file type in `feature-extraction/tools/parsers/`. Within this file add a file called `parse.py` which contains a function called `parse()`. This function must take the path to the file as a parameter and return the contents of the labels file in an array.

By using the same naming conventions the tool does not need to be updated. Instead just include the relevant names in the configuration file.

### Image Processing Config Files

The image processing configurations contain all the same information as the inception configuration files.
In addition to the basic details the configuration file will also need to include settings to control the individual feature extraction techniques. The output of these techniques is concatenated to make the final feature outputs.

The following settings are available:

* `grey_required` - A boolean. Must be true if the glcm extractor is being used. 
* `glcm` - A dictionary containing an array of the GLCM features to extract.
* `orb` - A dictionary containing ORB extraction settings.
* `kmeans` - A dictionary containing the number of k-means clusters to extract.

A technique will not be used for extraction if a it's settings dictionary is omitted from the configuration file.

For more information about the available values for each technique visit the [skimage](http://scikit-image.org/docs/dev/api/skimage.html) documentation.



