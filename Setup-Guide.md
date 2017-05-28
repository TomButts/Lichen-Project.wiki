talk about how the tools are run from command line

### Dependencies

**train.py and evaluate.py**

* [sklearn 0.18](http://scikit-learn.org/stable/index.html)

**extract.py and transform.py**

* [skimage 0.13.0](http://scikit-image.org/)

**extract.py**

* [progressbar](https://github.com/niltonvolpato/python-progressbar)
* [TensorFlow 1.0](https://github.com/tensorflow/tensorflow)

The inception-resnet-v2 model from [TF Slim](https://github.com/tensorflow/tensorflow/tree/master/tensorflow/contrib/slim) is also required. Once slim has been downloaded make sure the `slim_folder_path` in the inception `feature_extractor.py` is pointed to your slim folder location. Then run `setup_inception.py` in order to download a checkpoint file containing the trained network weights.

**interactive_crop.py**

* [OpenCV 2.2.0](http://www.lfd.uci.edu/~gohlke/pythonlibs/#opencv)