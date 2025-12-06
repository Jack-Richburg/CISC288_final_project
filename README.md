
# Sports Image Classification Project

## Team Member
- Jack Richburg

## Project Overview
This project classifies images of sports into 8 categories using a Convolutional Neural Network (CNN) implemented in PyTorch. The goal is to train a model that can accurately predict the sport depicted in a given image.

## Dataset Details
- Dataset: 100 Sports Image Classification (subset of 8 classes)
- Classes: baseball, basketball, bowling, football, golf, hockey, tennis, volleyball
- Train/Validation/Test split: 80% / 10% / 10%
- Source: [Kaggle](https://www.kaggle.com/datasets/gpiosenka/sports-classification)

## Preprocessing Steps
- Resize images to 128x128 pixels
- Normalize images (mean=[0.5,0.5,0.5], std=[0.5,0.5,0.5])
- Data augmentation for training set:
  - Random horizontal flip
  - Random rotation of 10 degrees

## Model Architecture
- CNN with 3 convolutional layers
- Batch normalization + ReLU activations
- MaxPooling after each conv layer
- Fully connected layers with dropout (0.5)
- Output layer: 8 units (one per class)

## Training Details
- Loss function: CrossEntropyLoss
- Optimizers: Adam and SGD with momentum
- Epochs: 15
- Batch size: 32
- Device: GPU/CPU

## Results
- Validation Accuracy (Adam): ~77.5%
- Validation Accuracy (SGD): ~12.5%
- Test Accuracy (Adam): ~77.5%
- Confusion matrix and classification report generated in notebook
- Training vs validation loss plots generated

## How to Run
1. Upload `sports_subset.zip` in Colab
2. Unzip to `sports_data/`
3. Run the notebook from top to bottom (cell by cell)
4. Model checkpoints saved as `.pth` files:
   - `sports_cnn_model.pth` (entire model)
   - `sports_cnn_state_dict.pth` (model state_dict)

## Key Discussion Points
- Adam optimizer significantly outperforms SGD in this project.
- Data augmentation improves generalization for the validation set.
- Some classes (like football) are harder to classify, likely due to fewer distinctive visual features in the dataset.

## References
- PyTorch Documentation: https://pytorch.org/docs/stable/index.html
- Kaggle Dataset: 100 Sports Image Classification
