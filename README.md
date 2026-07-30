# Neural Style Transfer

## Overview

Neural Style Transfer (NST) is a Deep Learning technique that combines the content of one image with the artistic style of another image to generate a new visual representation.

This project uses a Convolutional Neural Network (CNN) to extract:
- **Content features** from the input image
- **Style features** from the style reference image

The model then combines both features to create a style-transferred image while preserving the original content structure.

---

## Project Demo

### NST Demonstration

<img src="images/NST_Demonstration.png" width="900"/>

---

## How Neural Style Transfer Works

The process consists of three main steps:

### 1. Content Image

The content image provides the main structure, objects, and details that should be preserved.

Example:
- Landscape
- Portrait
- Building
- Natural scene


### 2. Style Image

The style image provides artistic characteristics such as:

- Colors
- Textures
- Patterns
- Brush strokes
- Artistic appearance


### 3. Feature Combination

The Deep Learning model extracts features from both images and combines them to create a transformed image.
