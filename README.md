# Machine Learning in Python

Thirteen notebooks covering classification, regression, dimensionality reduction, clustering, probabilistic models and neural networks, mostly implemented from scratch in NumPy with PyTorch for the CNN work. Notebook outputs are cleared; the rendered HTML links show results where available.

The `data/` folder holds only small sample files; larger datasets used by some notebooks are not included.

## Numerical Computing with NumPy
Vectorized computing: broadcasting, matrix operations and the math underlying later models.

[Notebook](https://github.com/mohassan99/Machine-Learning-in-Python/blob/main/W01_Practice_Programming_1B_Numpy.ipynb)

## Basic Classification
A Gaussian Naive Bayes classifier written in NumPy, including handling of missing feature values.

[Notebook](https://github.com/mohassan99/Machine-Learning-in-Python/blob/main/NaiveBayesClassification.ipynb)

## Image Classification
Naive Bayes versus Random Forests on image data, comparing accuracy, speed and interpretability.

[Notebook](https://github.com/mohassan99/Machine-Learning-in-Python/blob/main/W03-ClassifyingImages.ipynb) · [Rendered](https://github.com/mohassan99/Machine-Learning-in-Python/blob/main/W03-ClassifyingImages.html)

## SVM with Stochastic Gradient Descent
A support vector machine trained with stochastic gradient descent (SGD), updating on one example at a time so it scales to large data.

[Notebook](https://github.com/mohassan99/Machine-Learning-in-Python/blob/main/W04-SGDSVM.ipynb) · [Rendered](https://github.com/mohassan99/Machine-Learning-in-Python/blob/main/W04-SGDSVM.html)

## Linear Regression
Multiple linear regression fit from first principles, with residual diagnostics and model evaluation.

[Notebook](https://github.com/mohassan99/Machine-Learning-in-Python/blob/main/W05Regression.ipynb) · [Rendered](https://github.com/mohassan99/Machine-Learning-in-Python/blob/main/W05Regression.html)

## Regularized Regression with glmnet
Ridge, Lasso and Elastic Net with 10-fold cross-validated penalty selection using the glmnet library, plus a Box-Cox target transform and Elastic Net logistic regression for credit default.

[Notebook](https://github.com/mohassan99/Machine-Learning-in-Python/blob/main/GLMnet.ipynb)

## Dimensionality Reduction
Principal Component Analysis (PCA) via singular value decomposition (SVD), NIPALS (an iterative method) and Principal Coordinate Analysis.

[Notebook](https://github.com/mohassan99/Machine-Learning-in-Python/blob/main/PCA.ipynb) · [Rendered](https://github.com/mohassan99/Machine-Learning-in-Python/blob/main/W07-PCA.html)

## Clustering
k-means and variants, plus vector quantization.

[Notebook](https://github.com/mohassan99/Machine-Learning-in-Python/blob/main/Clustering.ipynb) · [Rendered](https://github.com/mohassan99/Machine-Learning-in-Python/blob/main/W08-Clustering.html)

## High-Dimensional Classification
Classifying 14 daily activities from wrist-worn accelerometer recordings using vector-quantized features.

[Notebook](https://github.com/mohassan99/Machine-Learning-in-Python/blob/main/HiDimClassification.ipynb)

## Topic Modeling with EM
A multinomial mixture topic model fit with the Expectation-Maximization (EM) algorithm, implemented from scratch in NumPy using log-space arithmetic for numerical stability.

[Notebook](https://github.com/mohassan99/Machine-Learning-in-Python/blob/main/EMTopicModel.ipynb)

## Image Segmentation with EM
A Gaussian mixture model fit by EM to cluster pixel colors and segment images into 10, 20 and 50 regions.

[Notebook](https://github.com/mohassan99/Machine-Learning-in-Python/blob/main/EMSegmentation.ipynb)

## Image Denoising with Mean Field Inference
Mean Field inference on a probabilistic graphical model to restore noisy MNIST digits.

[Notebook](https://github.com/mohassan99/Machine-Learning-in-Python/blob/main/MeanField.ipynb) · [Rendered](https://github.com/mohassan99/Machine-Learning-in-Python/blob/main/W12-MeanField.html)

## Convolutional Neural Networks
CNNs in PyTorch for CIFAR-10 and MNIST image classification.

[Notebook](https://github.com/mohassan99/Machine-Learning-in-Python/blob/main/CNN.ipynb) · [Rendered](https://github.com/mohassan99/Machine-Learning-in-Python/blob/main/W13-CNN.html)

## Tech Stack
Python · NumPy · glmnet · PyTorch · scikit-learn · pandas · Matplotlib · Jupyter
