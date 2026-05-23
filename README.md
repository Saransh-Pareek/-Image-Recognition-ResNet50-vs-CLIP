# Image Recognition: ResNet50 vs CLIP Comparison

A deep learning project comparing two state-of-the-art image recognition models — **ResNet50** and **OpenAI CLIP** — trained and evaluated on a dataset of 44,000 images.

## Overview

This project benchmarks ResNet50 (a traditional CNN-based classifier) against CLIP (a vision-language model) for image recognition tasks. The goal is to evaluate accuracy, inference speed, and generalisation capability across both architectures.

## Project Structure

```
├── MLGroupProject.ipynb   # Main notebook: training, evaluation, comparison
├── ML1.png                # Sample result / architecture diagram
├── Hitters.csv            # Supporting dataset
└── ML REPORT.pdf          # Full project report with results and analysis
```

## Key Highlights

- **Dataset**: 44,000 labelled images
- **Models compared**:
  - ResNet50 — fine-tuned CNN for image classification
  - CLIP (ViT-B/32) — zero-shot and fine-tuned vision-language model
- **Metrics**: Top-1 accuracy, Top-5 accuracy, inference time, confusion matrix
- **Frameworks**: PyTorch, torchvision, OpenAI CLIP

## Results Summary

The notebook contains a full head-to-head comparison of both models including:
- Training curves
- Accuracy benchmarks
- Visual prediction examples
- Qualitative analysis

## Tech Stack

- Python 3
- PyTorch & torchvision
- OpenAI CLIP
- scikit-learn
- matplotlib / seaborn
- Jupyter Notebook

## How to Run

```bash
pip install torch torchvision clip-by-openai scikit-learn matplotlib

jupyter notebook MLGroupProject.ipynb
```

## Author

Saransh Pareek — Master of Data Science, University of Queensland
