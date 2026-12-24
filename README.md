Vertebral Column Abnormality Screener. 

## Input Features
1. pelvic incidence
2. pelvic tilt
3. lumbar lordosis angle
4. sacral slope
5. pelvic radius
6. grade of spondylolisthesis 

## Model Architecture
 Layer 1 : 6 -> 32
 Layer 2 : 32 -> 32
 Layer 3 : 32 -> 2

 ## Approach
 1. Feature Standardization - Scaled inputs using statistics. i.e. X_normalized = (X - X.mean)/(X.standard_deviation)
 2. Dropout - While training, randomly set half of the activations to zero.
 3. Implemented Weight Decay (L2 regularization) to keep weights small and prevent overfitting.

 Result :- ~88% accuracy.

 The Dataset is attached in the repo. 
 Credits for the dataset:- https://www.kaggle.com/datasets/jessanrod3/vertebralcolumndataset
