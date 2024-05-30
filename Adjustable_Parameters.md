# Adjustable Parameters

- Last Modified: 2024-05-29
- Author: Phill Weston

## Introduction

This document provides an overview of the adjustable parameters used in the hard drive failure prediction project. The parameters cover various aspects of the project, including training parameters, feature selection, dataset balancing, and model architecture. By adjusting these parameters, users can customize the project to suit their specific requirements and optimize the performance of the predictive model.

## Training Parameters

- `model`: The disk model for training the model.
  - Default: `ST4000DM000`
  - Example: `ST4000DM000`
- `years`: The years to include in the training data.
  - Default: `2013` or `['2013', '2014']`
  - Example: `['2013', '2014', '2015', '2016', '2017']`
- `windowing`: The windowing parameter to enable rolling window for dataset splitting.
  - Default: `1`
  - Example: `1` or `0`
- `min_days_HDD`: The minimum number of days a hard drive should be in operation to be included in the training data.
  - Default: `115`
  - Example: `115`
- `days_considered_as_failure`: The number of days to consider a hard drive as failed.
  - Default: `7`
  - Example: `7`
- `test_train_perc`: The percentage of data to use for testing.
  - Default: `0.3`
  - Example: `0.3`
- `oversample_undersample`: The parameter to enable oversampling or undersampling.
  - Default: `2`
  - Example: `0` or `1` or `2`
- `balancing_normal_failed`: The balancing factor for normal and failed hard drives.
  - Default: `20`
  - Example: `20`
- `history_signal`: The history for time series data signal analysis, also known as the rolling window size.
  - Default: `32`
  - Example: `32`
- `classifier`: The classifier to use for training the model.
  - Default: `TCN`
  - Example: `RandomForest` or `TCN` or `LSTM`
- `perform_features_extraction`: The parameter to enable feature extraction. (Not tested)
  - Default: `False`
  - Example: `True` or `False`
- `CUDA_DEV`: The CUDA device to use for training the model.
  - Default: `0`
  - Example: `0` or `1` or `2`
- `ranking`: Enable automatically select the best features.
  - Default: `False`
  - Example: `True` or `False`
- `num_features`: The number of features to select.
  - Default: `18`
  - Example: `18`
- `overlap`: The overlap parameter tor selecting the overlap option.
  - Default: `1`
  - Example: `0` or `1` or `2`
- `split_technique`: The technique to split the dataset.
  - Default: `random`
  - Example: `random` or `hdd` or `date`
- `interpolate_technique`: The technique to interpolate the missing values.
  - Default: `None`
  - Example: `None` or `linear` or `time`, etc.
