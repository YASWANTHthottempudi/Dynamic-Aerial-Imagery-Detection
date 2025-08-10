# Dynamic Aerial Imagery Detection

This repository contains a machine learning project focused on detecting changes in aerial imagery over time. The project uses computer vision and deep learning techniques to analyze satellite and aerial images for change detection applications.

## Project Structure

```
Major/
├── Dataset/
│   └── Dataset/
│       └── MSOSCD/
│           └── val/
│               └── sar/
│                   └── [SAR image files (.tif)]
├── Models/
│   └── RCNN/
│       ├── Input/
│       │   └── time1/
│       │       └── [Input images (.png)]
│       └── Preprocessed/
│           └── time1/
│               └── [Preprocessed images (.png)]
└── New Dataset/
    └── New folder/
        ├── time1/
        │   └── [Original images (.png)]
        └── Preprocessed/
            └── time1/
                └── [Preprocessed images (.png)]
```

## Dataset

The project uses multiple datasets:

1. **MSOSCD Dataset**: Contains SAR (Synthetic Aperture Radar) images in TIFF format for validation
2. **RCNN Input Dataset**: Contains PNG images for RCNN model training
3. **New Dataset**: Contains both original and preprocessed images for model development

## Models

- **RCNN (Region-based Convolutional Neural Network)**: Used for object detection and change detection in aerial imagery

## Usage

This repository contains:
- Raw aerial imagery data
- Preprocessed images for model training
- Model development files
- Validation datasets

## Technologies Used

- Python
- Computer Vision
- Deep Learning
- RCNN Architecture
- Image Processing

## License

This project is for research and educational purposes.

## Author

YASWANTHthottempudi
