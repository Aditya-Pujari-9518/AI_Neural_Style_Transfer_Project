# AI Neural Style Transfer

A deep learning web application that applies the artistic style of one image to the content of another using Neural Style Transfer (NST). Upload a content image and a style image, and the app renders a new image that preserves the structure of the content while adopting the visual style — brushstrokes, color palette, and texture — of the reference artwork.

## Overview

This project implements a CNN-based Neural Style Transfer pipeline that balances **content preservation** and **style intensity**, allowing users to generate stylized images through a simple web interface.

## Features

- Upload any content image and any style image
- CNN-based feature extraction for content and style representation
- Adjustable balance between content preservation and style intensity
- Simple, browser-based interface for image upload and style rendering
- Outputs a stylized image combining both inputs

## Tech Stack

- **Language:** Python
- **Core Technique:** Convolutional Neural Networks (CNN) for feature extraction
- **Interface:** HTML-based web interface for image upload and rendering
- **Deployment:** Web app

## How It Works

1. **Content Extraction** — A pretrained CNN extracts high-level content features from the content image, capturing its structure and layout.
2. **Style Extraction** — The same network extracts style features (via feature correlations) from the style image, capturing its textures, colors, and patterns.
3. **Optimization** — A generated image is iteratively updated to minimize a combined loss function:
   - **Content Loss** — how much the generated image's content deviates from the content image
   - **Style Loss** — how much the generated image's style deviates from the style image
4. **Rendering** — The final stylized image is rendered and served back to the user through the web interface.

## Project Timeline

Built between February 2026 and April 2026.

## Getting Started

```bash
# Clone the repository
git clone https://github.com/Aditya-Pujari-9518/<repo-name>.git
cd <repo-name>

# Install dependencies
pip install -r requirements.txt

# Run the app
python app.py
```

Then open your browser at `http://localhost:5000` (or the port specified in the app) to upload images and generate stylized results.

## Usage

1. Launch the app.
2. Upload a **content image** (the photo you want to stylize).
3. Upload a **style image** (the artwork whose style you want to apply).
4. Adjust the style/content balance if the option is available.
5. Generate and download your stylized image.

## Future Improvements

- Add real-time style preview
- Support batch processing of multiple content images
- Add a gallery of preset style images
- Optimize inference speed for faster rendering

## Author

**Aditya Pujari**
GitHub: [Aditya-Pujari-9518](https://github.com/Aditya-Pujari-9518)
