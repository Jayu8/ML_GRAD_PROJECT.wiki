1. **models folder:**
Different Machine Learning models are implemented in this folder.
2. **data folder:**
Contains the data that we use in the models
3. **blend and ensemble folders:**
To store the CSV files of Cross-Validation probabilities and Class probabilities of ML models. These CSV files are used during ensembling of the Models.
4. **output:**
The output CSV file of the class probabilities after ensembling of ML models is stored here.
5. **otto_utils:**
This folder contains files which are used throughout the project.
   * const.py ->  Defines the constants used in the program
   * utils.py ->  Defines main utilities like loading the data, saving the files, naming of the files etc.
   * blender.py -> Code for blending diffrent ML algorithms from the blend folder which are used as weights
   * ensembler.py -> Code for ensembling the ML algorithms together and saving it into the output folder as class probabilities.
6. **Test and Results_intermediate folders:**
These are used for testing purposes, not used for any functionality.

 

