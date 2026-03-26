# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an AI-based construction progress monitoring system using YOLO (Ultralytics YOLOv8) for object detection and multi-task learning. The project combines object detection with progress regression to estimate construction completion percentages from images.

### Key Architecture

- **Multi-task learning**: Object detection (YOLO) + progress regression
- **Extended YOLO model**: Custom `YOLOWithProgress` class adds a regression head for progress percentage prediction
- **Monolithic architecture** with modular components: annotation, data processing, training
- **Progress-aware dataset**: Images organized by completion percentage folders (10%, 15%, 20%, etc.)

## Common Commands

### Annotation
```bash
# Start annotation tool for labeling images
python annotate.py
```
- Images are processed in progress order (lowest to highest percentage)
- Use mouse to draw bounding boxes, then select class ID
- Keyboard shortcuts: `n` (next), `q` (quit), `d` (delete last box)
- Resumes from last unannotated image automatically

### Dataset Preparation
```bash
# Split dataset into train/val/test sets
python split_dataset.py
```
- Reads images from progress-labeled subfolders
- Creates splits according to ratios in `configs/dataset.yaml` (default: 70/20/10)
- Copies both images and corresponding labels

### Training
```bash
# Train the model
python train.py
```
- Uses configuration from `configs/training.yaml`
- Loads YOLOv8n model from `models/yolov8n.pt` by default
- Saves trained model to `models/construction_progress.pt`

### Docker
```bash
# Build and start services
docker compose up -d --build

# Stop services
docker compose down
```

## Project Structure

```
├── configs/
│   ├── annotation.yaml    # Annotation tool configuration (classes, paths)
│   ├── dataset.yaml      # Dataset splitting configuration
│   └── training.yaml     # Training parameters (epochs, batch size, device)
├── datasets/
│   ├── construction_raw_images/  # Raw images organized by progress folders (10%, 15%, 20%, etc.)
│   ├── labels/                 # YOLO format annotations with progress metadata
│   ├── train/                  # Training split (images/ + labels/)
│   ├── val/                    # Validation split
│   └── test/                   # Test split
├── models/
│   ├── yolov8n.pt            # Pretrained YOLO model
│   └── construction_progress.pt  # Trained model output
├── memory-bank/               # Project context and documentation
├── runs/                     # Training outputs and logs
├── annotate.py               # Annotation tool with progress tracking
├── custom_dataset.py         # PyTorch dataset loader for multi-task learning
├── split_dataset.py          # Dataset splitting script
├── train.py                 # Training script with custom YOLO+Progress model
└── data.yaml                # YOLO dataset configuration (paths, classes)
```

## Configuration Files

### Annotation (`configs/annotation.yaml`)
- `image_dir`: Path to raw images directory
- `output_dir`: Path for saving annotations
- `classes`: List of class names (foundation, column, beam, roof, wall, floor)

### Dataset (`configs/dataset.yaml`)
- `images_dir`: Source images directory
- `labels_dir`: Source labels directory
- `output_dir`: Output directory for splits
- `train_ratio/val_ratio/test_ratio`: Split proportions
- `seed`: Random seed for reproducibility

### Training (`configs/training.yaml`)
- `data`: Path to data.yaml
- `epochs`: Number of training epochs
- `imgsz`: Input image size
- `batch`: Batch size
- `device`: GPU device ID (0, 1, etc.) or CPU
- `model_path`: Path to pretrained model
- `save_path`: Path to save trained model
- `export_format`: Model export format (onnx)

## Technical Stack

- **ML Framework**: Ultralytics YOLOv8 (built on PyTorch)
- **Computer Vision**: OpenCV
- **Language**: Python 3.8+
- **Dependencies**: `ultralytics==8.3.174` (includes PyTorch, torchvision, etc.)
- **Containerization**: Docker with Ultralytics image

## Dataset Format

### Image Organization
Images are organized in progress-labeled subfolders:
```
datasets/construction_raw_images/
├── 10%/
│   ├── image1.jpg
│   └── image2.jpg
├── 15%/
├── 20%/
└── ...
```

### Annotation Format
Annotations are in YOLO format with progress metadata:
```
# progress: 10.0
0 0.5 0.5 0.2 0.3
1 0.7 0.8 0.1 0.2
```
- Lines starting with `# progress:` store completion percentage
- Other lines: `class_id x_center y_center width height` (normalized 0-1)

## Development Guidelines

### Code Standards
- Follow PEP8 style guide
- Use type hints for all functions and methods
- Include Google-style docstrings
- Use `pathlib` for file operations
- Use `logging` module for debug and info messages (DEBUG level)
- Externalize configuration to YAML files

### Memory Bank
The `memory-bank/` directory contains project context:
- `projectbrief.md`: Project overview and goals
- `systemPatterns.md`: Architecture and design decisions
- `techContext.md`: Technical stack and dependencies
- `activeContext.md`: Current work and recent changes

## Important Implementation Details

### Custom Model Architecture
The `YOLOWithProgress` class (in `train.py`) extends base YOLO with:
- Detection head: Original YOLO object detection
- Progress head: Regression head for predicting 0-1 completion percentage
- Feature extraction: Uses YOLO backbone features

### Annotation Workflow
- Images are sorted by progress percentage automatically
- Resume capability: Tracks last annotated image
- Progress metadata extracted from folder names and saved in annotations
- YOLO format: Normalized coordinates (0-1 range)

### Training Pipeline
- Multi-task loss: Detection loss + Progress regression loss
- Custom PyTorch dataset loader handles both bounding boxes and progress labels
- Progress labels with -1.0 indicate missing/unknown progress
- Uses Adam optimizer with 1e-4 learning rate

## Dataset Constraints
- Current dataset limited to 50% completion images
- 5 construction element classes: foundation, column, beam, roof, wall, floor
- Images may have varying quality and angles
- Progress percentage is approximate based on folder organization

## CI/CD
- Jenkins pipeline in `Jenkinsfile` for deployment
- Docker Compose for containerized deployment
- Deployment triggered on master branch
