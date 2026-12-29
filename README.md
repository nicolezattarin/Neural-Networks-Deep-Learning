<p align="center">
  <img src="assets/cover.png" alt="A pixelated boot and its reconstructions after one, two, five and ten training epochs" width="100%" />
</p>

# Neural Networks and Deep Learning

This repository contains my solutions to the programming assignments of the Neural Networks and Deep Learning course of the University of Padova a.y. 2022/2023.

## Table of Contents

#### 1) Linear Regression with Least Squares
In [LSlinear_regression](https://github.com/nicolezattarin/Neural-Networks-Deep-Learning/blob/main/src/LSlinear_regression.ipynb) we provide a basic implementation of linear regression using least squares, both with and without regularization. 

#### 2) Introduction to PyTorch functionalities
The notebook available at [PyTorch](https://github.com/nicolezattarin/Neural-Networks-Deep-Learning/blob/main/src/PyTorch_basics.ipynb) provides a brief introduction to the PyTorch functionalities, such as the definition of tensors, the use of autograd, the definition of neural networks and datasets, the use of optimizers and the definition of loss functions.

#### 3) Regression with Feedforward Neural Networks
Example of a feed forward neural network for linear regression, implemented with PyTorch. The notebook is available at [PyTorch_linear_regression](https://github.com/nicolezattarin/Neural-Networks-Deep-Learning/blob/main/src/FFNN_regression.ipynb).

#### 4) Binary Classification with Feedforward Neural Networks
Example of a feed forward neural network for binary classification, implemented with PyTorch. The notebook is available at [PyTorch_binary_classification](https://github.com/nicolezattarin/Neural-Networks-Deep-Learning/blob/main/src/FFNN_classification.ipynb).
An example of model and classification results is shown below.
<p float="center">
  <img src="imgs/classifier_ex.png" width="400" />
  <img src="imgs/model_class.png" width="400" />
</p>

#### 5) Residual Networks for Image Classification
We implement a ResNet model for image classification, the architecture is based on CNNs, along with the combination of convolutional and identity blocks. The notebook is available at [ResNet](https://github.com/nicolezattarin/Neural-Networks-Deep-Learning/blob/main/src/ResNet.ipynb).

Example of the dataset and the model architecture is shown below.
<p float="center">
  <img src="imgs/convresnet.png" width="550" />
  <img src="imgs/resnet.png" width="200" />
</p>

#### 6) Inception-v4 network for Image Classification
We implement an Inception-v4 model for image classification,
the architecture consists of three different block types: *Inception blocks*, the *Reduction blocks* and *stem block*. The notebook is available at [Inception-v4](https://github.com/nicolezattarin/Neural-Networks-Deep-Learning/blob/main/src/inceptionv4.ipynb).


<p align="center">
 <img src="imgs/Inceptionv4.png" width="400" />
</p>

The dataset is the same as in the previous exercise.

#### 7) CNN autoencoder
We implement a CNN autoencoder for image reconstruction and test it on the Fashion MNIST dataset. The trained parameters are available in [params_CNNautoencoder](src/params_CNNautoencoder).
The encoder structure follows:
<p align="center">
 <img src="imgs/encoder.png" width="600" />
</p>


#### 8) GANs
In [GANs](https://github.com/nicolezattarin/Neural-Networks-Deep-Learning/blob/main/src/GANS.ipynb) we implement a GAN model for MNIST digit image generation.
The generation is structured as follows:
<p align="center">
 <img src="imgs/gan.png" width="600" />
</p>
