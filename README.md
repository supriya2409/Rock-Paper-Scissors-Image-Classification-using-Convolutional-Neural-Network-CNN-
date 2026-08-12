# Rock-Paper-Scissors-Image-Classification-using-Convolutional-Neural-Network-CNN-
Built a CNN-based image classification model to recognize Rock, Paper, and Scissors hand gestures. The project uses TensorFlow and Keras for image preprocessing, model training, and prediction, showcasing the effectiveness of deep learning in computer vision tasks.

# Project Description

The Rock Paper Scissors Image Classification project is a deep learning application that utilizes a Convolutional Neural Network (CNN) to accurately classify hand gesture images into one of three categories: Rock, Paper, or Scissors. The project demonstrates the practical implementation of CNNs for image classification by automatically learning visual features from image data without manual feature extraction.

The dataset consists of labeled images representing the three hand gestures. Before training the model, the images are preprocessed through resizing, normalization, and data augmentation techniques such as rotation, zooming, shearing, and horizontal flipping. These preprocessing steps improve the model's ability to generalize and perform well on unseen images.

The CNN architecture is built using multiple Convolutional Layers for feature extraction, ReLU Activation Functions to introduce non-linearity, Max Pooling Layers to reduce dimensionality, a Flatten Layer to convert feature maps into a one-dimensional vector, and Dense Layers for classification. The final output layer uses the Softmax activation function to classify each image into one of the three gesture classes.

The model is trained using the Adam optimizer and Categorical Crossentropy loss function, while its performance is evaluated using accuracy and validation loss. After training, the CNN is capable of recognizing and classifying new hand gesture images with high accuracy.

This project demonstrates the effectiveness of Convolutional Neural Networks in solving real-world computer vision problems and provides a strong foundation for advanced image recognition applications such as gesture recognition, sign language interpretation, and human-computer interaction systems.

# Project Objective

The primary objective of this project is to develop a Convolutional Neural Network (CNN) capable of accurately recognizing and classifying hand gesture images into Rock, Paper, or Scissors. The project aims to understand the complete deep learning workflow, including image preprocessing, image augmentation, CNN architecture design, model training, evaluation, and prediction. It also demonstrates how CNNs automatically extract visual features from images to perform multi-class image classification with high accuracy.
