
# CNN Image Classification -- Intel Image Classification Dataset
## 1. Project Overview
This project uses a Convolutional Neural Network (CNN) to classify
natural scene images into six categories from the Intel Image
Classification Dataset. It covers image loading, preprocessing, data
augmentation, CNN model building, training, evaluation, and prediction
visualization.
## 2. Dataset
The dataset contains six classes: - Buildings - Forest - Glacier - Mountain - Sea - Street

Dataset folders: - seg_train/seg_train -- training and validation
images - seg_test/seg_test -- final testing images -
seg_pred/seg_pred -- unlabeled images for prediction

The training folder is split into 80% training data and 20% validation
data.
## 3. Technologies and Libraries
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Pandas
- Scikit-learn
## 4. Data Preprocessing
1. Images are loaded using image_dataset_from_directory.
2. Images are resized to 150 × 150 pixels.
3. Batch size is 32.
4. Training data is split into 80% training and 20% validation.
5. Pixel values are normalized to the range 0--1 using
   Rescaling(1./255).
6. Data augmentation is applied during training using random rotation,
   horizontal flipping, zooming, and translation.
7. The test dataset is loaded separately and is not used to train the
   model.
5. CNN Model Architecture
  Layer                    Configuration
  Input                    150 × 150 × 3
Data augmentation        Random rotation, flip, zoom, translation
Normalization            Rescaling by 1/255
Conv2D 1                 32 filters, 3 × 3, ReLU
MaxPooling2D 1           2 × 2
Conv2D 2                 64 filters, 3 × 3, ReLU
MaxPooling2D 2           2 × 2
Conv2D 3                 128 filters, 3 × 3, ReLU
MaxPooling2D 3           2 × 2
GlobalAveragePooling2D   Feature aggregation
Dense                    128 units, ReLU
Dropout                  0.5
Output Dense             6 units, Softmax

The model uses three convolutional layers to learn image features and a
six-unit softmax output layer to predict one of the six classes.
## 6. Model Compilation and Training
- Optimizer: Adam
- Loss function: Sparse Categorical Crossentropy
- Metric: Accuracy
The model is trained using the training dataset and evaluated during
training using the validation dataset. Early stopping and model
checkpoint callbacks monitor validation loss and preserve the best model
weights.
## 7. Model Evaluation and Results
The trained model is evaluated on the separate test dataset.

  Metric                    Result
  Training Accuracy         78.82%
Validation Accuracy       73.69%
Test Accuracy             77.53%
Test Loss                   0.61
Total Test Images          3,000
Correct Predictions        2,326
Incorrect Predictions        674

The model achieved approximately 77.53% test accuracy. It correctly
classified 2,326 images and misclassified 674 images out of 3,000 test
images.
## 8. Evaluation Methods
The model's performance is examined using: - Accuracy and loss -
Classification report (precision, recall, and F1-score) - Confusion
matrix - Visualization of sample test images with actual and predicted
labels

The confusion matrix shows correct predictions on its diagonal and
misclassifications outside the diagonal.
## 9. Prediction Visualization
Ten random images are selected from the test dataset. For each image,
the actual class label is compared with the model's predicted class
label. This helps visually inspect the model's classification
performance.
## 10. Conclusion
- A CNN model was developed to classify images into six natural scene
  categories.
- Image resizing, normalization, and data augmentation were used
  during preprocessing.
- The model achieved 77.53% test accuracy on 3,000 test images.
- It correctly classified 2,326 images and misclassified 674 images.
- The classification report, confusion matrix, and prediction
  visualizations were used to assess model performance.
- The results show that the model can recognize many scene images,
  while further model and hyperparameter improvements may help reduce
  misclassification.
