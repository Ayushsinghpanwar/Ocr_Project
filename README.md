# Ocr_Project

Optical Character Recognition (OCR) with CNN
This project implements a Convolutional Neural Network (CNN) to perform Optical Character Recognition (OCR) on a custom dataset of characters and digits. The model is built using TensorFlow and Keras and is trained to recognize a range of alphanumeric characters.

Project Structure
The repository contains the following key files and directories:

Ocr_Project.ipynb: A Jupyter Notebook detailing the entire process from data loading and preprocessing to model training and evaluation.

ocr_model.h5: The trained CNN model saved in HDF5 format.

label_encoder.pkl: A pickle file containing the LabelEncoder object, which is essential for mapping the numerical predictions of the model back to their corresponding characters and digits.

Ocrdata.zip: The zipped dataset containing training_data and testing_data directories.

Dataset
The dataset is organized into training_data and testing_data folders. Each folder contains subdirectories named after the character or digit they represent (e.g., 'A', 'B', '1', '2'). Each subdirectory holds grayscale images of that specific character.

Model Architecture
The CNN model is a sequential model with the following layers:

Conv2D: A convolutional layer with 32 filters, a 3x3 kernel, and ReLU activation.

MaxPooling2D: A pooling layer to downsample the feature maps.

Conv2D: A second convolutional layer with 64 filters, a 3x3 kernel, and ReLU activation.

MaxPooling2D: A second pooling layer.

Flatten: A layer that flattens the 2D feature maps into a 1D vector.

Dense: A fully connected layer with 128 neurons and ReLU activation.

Dropout: A dropout layer with a rate of 0.3 to prevent overfitting.

Dense: The final output layer with a softmax activation function, with the number of neurons equal to the number of unique classes (characters).

The model is compiled using the Adam optimizer and categorical cross-entropy as the loss function.

Results
The trained model achieves an accuracy of 97.72% on the testing dataset.
