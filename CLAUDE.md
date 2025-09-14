# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a house number plate detection dataset in YOLOv8 format from Roboflow. The dataset contains 2,882 images split across train/validation/test sets for detecting house number plates in street view images.

## Dataset Structure

- **Training set**: 2,018 images with labels
- **Validation set**: 576 images with labels  
- **Test set**: 288 images with labels
- **Format**: YOLOv8 (images in JPG format, labels in TXT format)
- **Classes**: Single class - 'house_number_plate' (class ID: 0)
- **Image size**: 640x640 pixels (stretched from original)

## Data Configuration

- `data.yaml` contains the dataset configuration for YOLOv8 training
- Labels are in YOLO format: `class_id x_center y_center width height` (normalized coordinates)
- Images are pre-processed with auto-orientation and resized to 640x640

## Directory Structure

```
.
├── train/
│   ├── images/     # Training images
│   └── labels/     # Training labels (.txt files)
├── valid/
│   ├── images/     # Validation images  
│   └── labels/     # Validation labels (.txt files)
├── test/
│   ├── images/     # Test images
│   └── labels/     # Test labels (.txt files)
├── data.yaml       # YOLOv8 dataset configuration
└── README.*.txt    # Dataset documentation
```

## Usage Notes

- This is a dataset repository, not a code repository
- To use this dataset for training, you'll need to install YOLOv8 (ultralytics) separately
- The dataset is licensed under CC BY 4.0
- Original source: https://universe.roboflow.com/unipi-knujy/house-number-plate