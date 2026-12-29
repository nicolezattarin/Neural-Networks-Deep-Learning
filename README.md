<p align="center">
  <img src="assets/cover.png" alt="Cover: a neural network built with spheres and rods" width="100%" />
</p>

# Neural Networks and Deep Learning

My solutions to the assignments of the Neural Networks and Deep Learning course at the University of Padova, academic year 2022/2023. They go from linear regression to generative models, mostly in PyTorch.

| Topic | Notebook |
| --- | --- |
| [Linear regression with least squares](#linear-regression-with-least-squares) | [`LSlinear_regression.ipynb`](src/LSlinear_regression.ipynb) |
| [Introduction to PyTorch](#introduction-to-pytorch) | [`PyTorch_basics.ipynb`](src/PyTorch_basics.ipynb) |
| [Feedforward networks](#feedforward-networks), regression | [`FFNN_regression.ipynb`](src/FFNN_regression.ipynb) |
| [Feedforward networks](#feedforward-networks), classification | [`FFNN_classification.ipynb`](src/FFNN_classification.ipynb) |
| [Residual networks](#residual-networks) | [`ResNet.ipynb`](src/ResNet.ipynb) |
| [Inception-v4](#inception-v4) | [`inceptionv4.ipynb`](src/inceptionv4.ipynb) |
| [Generative adversarial networks](#generative-adversarial-networks) | [`GANS.ipynb`](src/GANS.ipynb) |
| [Continual learning](#continual-learning) | [`continual_learning.ipynb`](src/continual_learning.ipynb) |
| [Convolutional autoencoder](#convolutional-autoencoder) | Trained weights in [`params_CNNautoencoder`](src/params_CNNautoencoder) |

## Linear regression with least squares

A basic implementation of linear regression, with and without regularization.

## Introduction to PyTorch

A short tour of the main PyTorch features: tensors, autograd, networks, datasets, optimizers and loss functions.

## Feedforward networks

Two examples of feedforward networks: one for linear regression and one for binary classification. For the classifier, the first figure marks the test points it gets wrong, and the second shows the regions of the two classes.

<p align="center">
  <img src="imgs/classifier_ex.png" alt="Test points, with the misclassified ones marked" width="400" />
  <img src="imgs/model_class.png" alt="Regions of the two classes" width="400" />
</p>

## Residual networks

A ResNet for image classification, built from convolutional blocks and identity blocks.

<p align="center">
  <img src="imgs/convresnet.png" alt="Convolutional block of the ResNet" width="550" />
  <img src="imgs/resnet.png" alt="ResNet architecture" width="200" />
</p>

## Inception-v4

An Inception-v4 network trained on the same dataset as the ResNet. It combines three types of block: the stem, the Inception blocks and the reduction blocks.

<p align="center">
  <img src="imgs/Inceptionv4.png" alt="Inception-v4 architecture" width="400" />
</p>

## Generative adversarial networks

A GAN that generates handwritten digits after training on MNIST.

<p align="center">
  <img src="imgs/gan.png" alt="Structure of the GAN" width="600" />
</p>

## Continual learning

A comparison of strategies to train a network on several tasks in sequence without forgetting the earlier ones. The notebook uses MNIST and covers the naive strategy, rehearsal and elastic weight consolidation (EWC).

## Convolutional autoencoder

An autoencoder that reconstructs images from Fashion MNIST. The reconstructions at each training epoch are saved for a code of [2 features](src/autoencoder_progress_2_features) and of [10 features](src/autoencoder_progress_10_features).

<p align="center">
  <img src="imgs/encoder.png" alt="Structure of the encoder" width="600" />
</p>
