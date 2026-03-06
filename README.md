Land-Use Classification in the Delhi-NCR Airshed

This project explores how satellite imagery and deep learning can be used to understand land-use patterns in the Delhi-NCR airshed region.

The goal was to build a small end-to-end pipeline that takes Sentinel-2 satellite image patches and predicts the dominant land-use category in that area. Understanding these patterns can help provide insights into urban growth, environmental changes, and regions that may contribute to pollution dynamics.

Project Idea

Satellite images contain a lot of information about how land is being used. In this project, I used machine learning and geospatial data processing to classify land into categories such as:

Built-up areas

Vegetation

Cropland

Water bodies

Other land types

The project combines remote sensing, geospatial analysis, and deep learning to automatically classify land-use from satellite imagery.

Workflow

The pipeline consists of several steps:

1. Spatial Processing

Loaded the Delhi-NCR boundary using GeoPandas

Generated a 60 × 60 km spatial grid for regional analysis

Filtered satellite image patches using their geographic coordinates

2. Label Generation

Used the ESA WorldCover 2021 dataset to generate labels

Extracted 128×128 land-cover patches from the raster data

Assigned labels using the dominant land-cover class

3. Model Training

Implemented a CNN model (ResNet18) using PyTorch

Trained the model to classify satellite images into land-use categories

4. Model Evaluation

The model was evaluated using:

Accuracy

F1-score

Confusion matrix

Prediction vs ground truth visualization

Dataset

The project uses the following datasets:

Sentinel-2 RGB image patches

Size: 128 × 128 pixels

Resolution: 10 m per pixel

ESA WorldCover 2021

Used to generate ground-truth land-cover labels.

Delhi-NCR GeoJSON boundary

Used to filter satellite images within the study region.

Tech Stack

Python

PyTorch

GeoPandas

Rasterio

Scikit-learn

Matplotlib

Results

The model was able to correctly identify many cropland and built-up areas. Some confusion occurred between vegetation and cropland, which is expected because both often appear visually similar in RGB satellite images.

Future Improvements

Some directions to improve this project:

Use multispectral Sentinel-2 bands instead of RGB only

Train deeper CNN models

Generate complete land-use maps for the entire region

Author
