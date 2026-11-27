# detect_img

Jupyter notebooks that load a Keras image-classification model (exported from Google Teachable Machine) and run predictions.

## Use cases

- Classify images with a model trained in Teachable Machine
- Learn the Keras load/predict workflow

## Features

- `keras_model.h5`, `model.h5`: trained models
- Notebooks with preprocessing (224×224, normalization) and prediction

## Tech stack

Python, TensorFlow/Keras, Jupyter, Pillow, NumPy

## Getting started

```bash
pip install tensorflow pillow numpy jupyter
jupyter notebook Untitled.ipynb
```

## Usage

Point the notebook at an image file and run all cells.

## Project structure

- `Untitled.ipynb`, `Untitled1.ipynb`
- model files

## Status

Learning project (2021).
