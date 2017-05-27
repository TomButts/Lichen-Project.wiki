This project has tools that facilitate two general approaches to classification of images. The main difference in the two approaches is the method of feature extraction. The 'image processing' extraction method is improved by using the segmentation tool on a dataset of images before running the image processing feature extractor. This approach is inspired by the approaches taken to image classification in plant disease classification problems ([[1|http://www.ijcaonline.org/volume17/number1/pxc3872754.pdf]]) [[[2|http://www.sciencedirect.com/science/article/pii/S0168169909000027]]].

The second feature extraction approach which was found to be more successful during research relies on using a pre-trained convolutional neural network as a general feature extractor [[[3|https://arxiv.org/abs/1403.6382]]]. This method does not require segmentation of images to be successful.

A typical approach to classification would be as follows:

1. Order images
2. Apply feature extraction
3. Run model selection using extracted feature set
4. Run evaluation on trained model set
5. Analyse results
6. Implement practical model

In order to extract features from an image dataset a labels file is required that specifies which class each image belongs to. This will be used during classifier training and evaluation. The [[order tool|Image Ordering]] allows a user to convert a group of named class folders to one folder of ordered images with a corresponding labels file. Both feature extractors can be applied to an ordered folder created by the order tool.

Once an ordered image folder with a corresponding labels file has been created a feature extractor can be used to create a feature set. More details on how to use the extractor tool can be found on the [[feature extraction|Feature Extraction]] page. The feature extraction tool will create a csv file containing feature data and class labels.

The extracted feature set can be used to train a model. The training system in this project runs a model selection algorithm that allows models to be trained using every possible combination of a group of user defined hyper parameters. See the scikit-learn [GridSearchCV](http://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GridSearchCV.html#sklearn.model_selection.GridSearchCV) documentation for more information. This training process creates a number of serialised object files which contain information and objects required for evaluation and further model implementation.

The evaluation tool can be ran on a training folder containing the aforementioned model training files. This will produce a group of csv files containing information that can be analysed in Excel or Numbers in order to find which model performed the best.

The best models for each cross validation scoring strategy used during model selection are saved in the training folder. Object files containing any feature selectors or scalers used during training are also included. This allows models trained using this system to be implemented in a practical environment.

