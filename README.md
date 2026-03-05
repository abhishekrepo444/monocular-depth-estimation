
# Monocular Depth Estimation with Structural Supervision

## Overview

This project implements monocular depth estimation using a convolutional encoder–decoder architecture.
The objective is to predict dense per-pixel depth maps from a single RGB image.

Depth estimation from monocular images is a fundamental problem in computer vision with applications in
robotics, autonomous navigation, scene understanding, and augmented reality. Unlike stereo or LiDAR-based
systems, monocular approaches must infer depth using learned visual cues such as perspective, shading,
texture gradients, and object scale.

This repository provides a clear implementation of a depth prediction pipeline using paired RGB and depth
data along with qualitative visualization of predictions.

---

## Dataset

Experiments are conducted using the NYU Depth V2 dataset.

NYU Depth V2 is a commonly used indoor RGB-D dataset consisting of RGB images paired with depth maps
captured using a Kinect sensor. The dataset contains indoor environments such as homes, offices,
and other structured scenes.

Dataset properties:

- Paired RGB and depth images
- Indoor scenes
- Pixel-aligned depth annotations
- Standard benchmark for indoor monocular depth estimation

---

## Method

The model follows a UNet-style encoder–decoder architecture.

### Encoder

The encoder extracts hierarchical visual features from the RGB image using stacked convolutional layers.
As depth increases, spatial resolution decreases while semantic feature representation becomes richer.

### Decoder

The decoder progressively upsamples feature maps to reconstruct the spatial resolution of the input image.
Skip connections between encoder and decoder layers help retain spatial details and improve reconstruction
quality of the predicted depth map.

### Output

The final network layer predicts a single-channel dense depth map representing the estimated depth value
for each pixel in the image.

---

## Training Objective

Training optimizes a composite objective consisting of:

**Mean Squared Error (MSE)**

Measures pixel-wise differences between predicted depth values and ground-truth depth.

**Structural Consistency Term**

Encourages spatial coherence and smoother depth transitions across neighboring pixels.

Combined objective:

Loss = MSE + Structural Consistency

---

## Evaluation Metrics

Model predictions are evaluated using commonly used depth estimation metrics:

**Root Mean Squared Error (RMSE)**  
Measures the square root of the average squared difference between predicted and ground truth depth.

**Absolute Relative Error (AbsRel)**  
Measures the relative deviation between predicted and ground truth depth.

**Threshold Accuracy (δ < 1.25)**  
Percentage of predicted pixels within a fixed tolerance of ground truth depth.

---

## Example Output

An example prediction visualization:

- RGB Input
- Ground Truth Depth
- Predicted Depth
- Absolute Error Map

The model captures overall scene geometry and major depth boundaries between objects.

---

## Notebook

The full implementation is available in:

perception.ipynb

The notebook includes:

- Dataset loading
- Model definition
- Loss function implementation
- Training loop
- Evaluation metrics
- Visualization of predictions

---

## Installation

Install dependencies:

pip install torch torchvision numpy matplotlib opencv-python imageio

---

## Running the Project

Open the notebook and run the cells sequentially:

perception.ipynb

This will:

1. Load the dataset
2. Initialize the model
3. Train the network
4. Evaluate predictions
5. Generate visualization outputs

---

## Repository Structure

monocular-depth-estimation/
│
├── README.md
├── perception.ipynb
├── sample_output.png
├── poster.png
└── paper.pdf

---

## Citation

If you use this project in your research or work, please cite it as:

@misc{kumar2026monocular,
  title={Monocular Depth Estimation with Structural Supervision},
  author={Kumar, Abhishek},
  year={2026},
  note={GitHub repository},
}

---

## Author

Abhishek Kumar
