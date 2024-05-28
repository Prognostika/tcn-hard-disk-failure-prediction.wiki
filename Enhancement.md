# Enhancement for the Hard Disk Failure Prediction Project

- Last Modified: 2024-05-17
- Author: Phill Weston

## Table of Contents

## Introduction

## Enhancement for Feature Selection

We can use the Genetic Evolution algorithm for enhanced feature selection after the initial t-test feature selection. The Genetic Evolution algorithm can be used to further refine the feature selection process by selecting the most relevant features based on their importance and interactions with other features. This can help improve the performance of the predictive model by reducing overfitting and increasing the generalization ability of the model.

> Paper reference: **Genetic Algorithm for feature selection in enhancing the hard disk failure prediction using artificial neural network**

## Enhancement for Dataset Partitioning

We can fix the unbalance of the dataset by using downsampling method to balance the dataset. Specifically, current code use SMOTE method to balance the dataset with 5 as resampler balance ratio. We can change this value to dynamically balance the dataset based on the number of samples in each class, we can also introduce time-based SMOTE to consider the time series nature of the data.
