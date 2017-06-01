The `/classification` folder contains resources capable of training and evaluating the performance of MLP and SVM classification models.

# Training

To train a classifier a user must run `train.py`. The training system runs using configurations files similar to other tools in this project. The classifier training tool makes feature selection and scaling available in the pre-training stages. The training tool runs a model selection scheme. Model selection trains many different models unlike the traditional approach of training one model. The process makes exploration of different model hyperparameters easier. The model selection scheme trains models using cross validation. The scoring strategy or strategies to use during cross validation is configurable. Using multiple scoring strategies may result in different 'best models' being found. The training tool currently supports selection of SVM and MLP network classifiers.

Once model selection is complete the tool allows the user to save relevant data. Relevant objects containing information, best models, fitted feature selection objects, fitted scalers and configuration settings are serialised using pickle. These pickle strings are then saved to file. These files can be used with the evaluation tool for deeper analysis of models. The training files contain all objects required to create a practical implementation of a trained classifier. 

## Configuration Files

The training process is controlled using information stated in configuration files. Example configuration files can be found in `/classification/configs/`. All custom configuration files must be placed in this folder. The configuration files contain a dictionary `options` that holds all of the settings needed during training. The following generic settings are available for both MLP and SVC models:

* `selectors` - This is a nested dictionary containing the following feature selection options. 
   * `variance_threshold` - This option enables the scikit-learn implementation of variance threshold selection. The value of this option corresponds to the `threshold` parameter of `sklearn.feature_selection.VarianceThreshold`.
   * `feature_percentile` - This option enables univariate selection handled by `sklearn.feature_selection.SelectPercentile`. The `mode` value refers to the name of an applicable scikit-learn `score_func` while the `percentage` settings refers to what percentage of the best features should be retained. 
* `scaling` - This option enables scaling. Scikit-learn's `StandardScaler` and `MaxAbsScaler` are available.  
* `training_path` - The path to the feature data and labels csv file.
* `test_path` - The path to the feature data and labels csv set aside later evaluation.
* `output_directory` - The directory to save the training folder in.
* `folder_name` - The name of the training folder which will contain all of the pickled training object files.
* `transform_factor` - A record of the augmentation factor applied to a feature set.

To apply feature selection or scaling simply add the options to the configuration dictionary. Omit the settings key in order to run training without the relevant pre-processing.

If settings for both feature selectors are present the variance threshold selector will be ran first.

In order to specify what model and parameters should be used during grid search a nested dictionary can be used. For an MLP classifier the dictionary must be called `mlp` while for an SVM classifier `svc` should be used. The model nested dictionary should contain the following settings:

* `tuned_parameters` - This corresponds to the `param_grid` parameter from scikit-learn's `sklearn.model_selection.GridSearchCV` object.
* `scoring_strategies` - This corresponds to the `scoring` parameter from scikit-learn's `sklearn.model_selection.GridSearchCV` object.
* `probability` - A boolean value to note if the classifier is being used in probability mode.

The `probability` setting must be included even on the MLP classifier which always operates in probability mode. Loss scoring strategies must only be used if a model is being used in probability mode.

## Usage

To use the training tool run the `train.py` script from the terminal with the -c option and the name of the configuration file to be used. The configuration name should not include .py. For example

`python train.py -c mlp_model`

By using the -d option instead the tool will ignore any output directory config information and save training files to a default unique location: `/classification/output/evaluations/`.

# Evaluation

The evaluation tool can be ran on a folder of training files created with the training tool. The tool evaluates models and writes relevant information to csv files. These files are contained within an evaluation folder.

## Output Files

The following output files are created during evaluation.

* `info.csv` - This file contains feature set meta information.
* `configuration.csv` - Contains pre-processing training information.
* `model_parameters.csv` - Contains keys evaluation data from the best models found during selection including: model parameters, model performance metrics and confusion matrices.

A folder containing these files is stored within the training directory which is being evaluated.

## Usage

To run the evaluation tool simply run `evalution.py` from the terminal with the -n option and the path to the training folder to evaluate as an argument. For example:

`python evaluate.py -n '/path/to/training/files/'`