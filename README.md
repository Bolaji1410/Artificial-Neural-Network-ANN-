# 🌸 Iris Flower Classification Using Artificial Neural Network (ANN)
### 📌 Project Overview

This project implements an Artificial Neural Network (ANN) to classify iris flowers into their respective species using the Iris dataset. The objective is to demonstrate how neural networks can be applied to a classic multi-class classification problem and to evaluate their effectiveness in learning patterns from numerical features.

The project covers data preprocessing, model building, training, evaluation, and performance analysis using a supervised learning approach.

### 🎯 Problem Statement

The Iris dataset consists of flower measurements belonging to three different species. Manually classifying flower species based on measurements such as petal and sepal dimensions can be inefficient and error-prone.

#### Goal:
To build a neural network model that accurately predicts the species of an iris flower based on its physical attributes.

### 📊 Dataset Description

The Iris dataset contains 150 observations with four numerical features and one categorical target variable.

#### Input Features

* Sepal Length

* Sepal Width

* Petal Length

* Petal Width

* Target Variable

* Iris Setosa

* Iris Versicolor

* Iris Virginica

### 🛠️ Tools & Technologies

* Python

* Pandas & NumPy – Data handling and preprocessing

* Matplotlib / Seaborn – Data visualization

* Scikit-learn – Dataset loading, encoding, scaling, and evaluation

* TensorFlow / Keras – Artificial Neural Network modeling

* Jupyter Notebook

### 🔍 Data Preprocessing

The following preprocessing steps were performed:

* Loaded the Iris dataset using Scikit-learn

* Converted target labels into numerical format

* Applied one-hot encoding for multi-class classification

* Scaled input features to improve ANN convergence

* Split the dataset into training and testing sets

### 🧱 Model Architecture

The Artificial Neural Network was designed with:

* Input Layer corresponding to the four input features

* Hidden Layers with Dense neurons and ReLU activation function

* Output Layer with Softmax activation to classify flower species

This architecture enables the model to learn non-linear relationships within the dataset.

### 🤖 Model Training

* Optimizer: Adam

* Loss Function: Categorical Cross-Entropy

* Evaluation Metric: Accuracy

* Model trained over multiple epochs

* Validation data used to monitor learning performance

### 📈 Model Evaluation

The trained model was evaluated using:

* Accuracy score on test data

* Confusion matrix

* Classification report (precision, recall, F1-score)

### Performance Insight

The model achieved high accuracy, demonstrating strong predictive capability in distinguishing between the three iris species.

### ✅ Results & Observations

* The ANN effectively learned the separation boundaries between flower species

* Petal length and petal width showed strong influence on classification accuracy

* The model generalized well on unseen test data with minimal overfitting

### 📌 Key Findings

* Artificial Neural Networks can successfully solve multi-class classification problems

* Feature scaling significantly improves neural network performance

* Even simple ANN architectures perform well on structured datasets like Iris

### 🚀 Conclusion

This project demonstrates the successful application of an Artificial Neural Network to a classic classification problem. By leveraging proper preprocessing, feature scaling, and neural network architecture, the model achieved reliable classification performance on the Iris dataset.

The project highlights the effectiveness of neural networks in pattern recognition and supervised learning tasks.


### 🔮 Future Improvements

* Hyperparameter tuning for improved performance

* Visualization of training loss and accuracy curves

* Feature importance analysis

* Deployment as a simple prediction web app

### 👤 Author

#### Bolaji Bello
*Data Analyst | Data Coach (Data Analysis & Data Science)*
