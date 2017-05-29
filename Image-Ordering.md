Running `order_images.py` orders an image dataset and creates a class labels file that corresponds to the image order.
Feature extractors are able to convert datasets in this ordered format into a feature set containing feature codes and corresponding class labels for each image. These feature sets can be used in supervised learning based classifier training and evaluation.

Two steps must be completed before running `order_images.py`. The first step is to organise images into folders named after the class of the images. Consider the following folder structure:

    -image-dataset    
        -car
            -car1.jpg
            -car2.jpg
            ...
        -boat
        -plane

The car folder only contains images of cars. The boat folder contains boats and the plane folder contains planes.

After the image dataset has been arranged correctly the `order_config.py` file needs to edited. Both order files can be found in the `utils` folder. The order config file is a python dictionary that contains information that the order process depends on:

* `input_directory` - The root folder of the images dataset. In the above example this would be the 'image-dataset' folder.
* `output_directory` - The location to store the ordered images and the labels file.
* `folder_names` - This dictionary element should contain an array of which folders to include in the ordering process. These folders should be within the `input_directory` folder.

The order of the `folder_names` array will dictate the order of the output images and labels. For example an array:

`['boat', 'car', 'plane']`

Would create an ordered version where boat images are labeled 1, car images are labeled 2 and plane images are labeled 3.

Once these steps have been completed simply run `order_images.py` without any options or arguments:

`python order_images.py` 
