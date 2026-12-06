# E-WASTE GARBAGE CLASSIFIER MODEL
# E-Waste Classification Using EfficientNetV2B0

## Project Overview

An AI-based image classification system designed to identify and categorize electronic waste (e-waste) into different categories using deep learning and computer vision.

The project uses transfer learning with the EfficientNetV2B0 architecture, pretrained on ImageNet, to classify uploaded e-waste images into one of ten categories.

The objective is to explore how deep-learning-based image classification can support automated identification and categorization of electronic waste.

## Objectives

- Develop an image classification model for identifying different categories of electronic waste.
- Apply transfer learning using a pretrained CNN architecture.
- Perform image preprocessing and data augmentation.
- Evaluate model performance using standard classification metrics.
- Visualize training performance and classification results.

## E-Waste Categories

The model classifies images into the following 10 categories:

- Battery
- Keyboard
- Microwave
- Mobile
- Mouse
- PCB
- Player
- Printer
- Television
- Washing Machine

## Dataset

The dataset was organized into three subsets:

| Dataset | Number of Images |
|---|---:|
| Training | 2,400 |
| Validation | 300 |
| Testing | 300 |
| Total | 3,000 |

Images were resized to 128 × 128 pixels before being supplied to the model.

## Technology Stack

- Python
- TensorFlow
- Keras
- EfficientNetV2B0
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Pillow

## Methodology

### 1. Data Preparation

The image dataset was divided into training, validation and testing subsets. TensorFlow's `image_dataset_from_directory()` utility was used to load images and their corresponding class labels.

### 2. Data Augmentation

Data augmentation techniques were applied to improve the model's ability to generalize to different image orientations and variations.

Techniques included:
- Random horizontal flipping
- Random rotation
- Random zoom

### 3. Transfer Learning

EfficientNetV2B0, pretrained on ImageNet, was used as the base architecture.

The original classification head was removed, and the pretrained network was adapted for the ten e-waste categories.

The first 100 layers were frozen, while the remaining trainable layers were fine-tuned for the classification task.

### 4. Model Architecture

The classification pipeline consisted of:

- Data augmentation
- EfficientNetV2B0 feature extraction
- Global Average Pooling
- Dropout regularization
- Dense classification layer with Softmax activation

The model was compiled using the Adam optimizer and Sparse Categorical Crossentropy loss.

### 5. Model Training

The model was trained using the training dataset and evaluated against the validation dataset.

An Early Stopping callback was implemented to monitor validation loss and restore the best-performing model weights.

### 6. Model Evaluation

The trained model was evaluated using the independent test dataset.

The following evaluation methods were used:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Training and validation accuracy and loss curves were also generated to understand model performance.

## Results

The model achieved the following performance on the test dataset:

| Metric | Result |
|---|---:|
| Test Accuracy | 95% |
| Test Loss | 0.1496 |
| Test Samples | 300 |

The classification report and confusion matrix were used to examine prediction performance across all ten categories.

## Challenges

- Handling visual similarities between certain e-waste categories.
- Improving model generalization across different image samples.
- Selecting an appropriate pretrained architecture.
- Managing training time and computational requirements.

## Future Improvements

- Develop an interactive image-upload interface.
- Expand the dataset with more diverse e-waste images.
- Explore model optimization and deployment.
- Improve usability through a web-based classification application.

## Author

**Pritika Biswas**

B.Tech – Computer Science and Engineering (Data Science)
