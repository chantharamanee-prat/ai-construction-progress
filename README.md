# AI Construction Progress Monitoring

A proof-of-concept project that uses YOLO-based machine learning for automated construction progress monitoring. This system combines object detection with progress regression to estimate construction completion percentages from site images.

## 🌟 Features

- **Multi-task Learning**: Simultaneous object detection and progress percentage prediction
- **YOLOv8-based**: Built on Ultralytics YOLOv8 for accurate object detection
- **Progress-aware Dataset**: Images organized by completion percentage for supervised learning
- **Interactive Annotation Tool**: Custom GUI tool for labeling construction elements
- **Flexible Configuration**: YAML-based configuration for easy parameter adjustment
- **Docker Support**: Containerized environment for consistent deployment

## 🎯 Use Case

This project demonstrates the feasibility of using computer vision for construction site monitoring. The model can:
- Detect key construction elements (foundation, columns, beams, roof, walls, floors)
- Estimate overall completion percentage from site photographs
- Assist project managers in tracking construction progress remotely

## 🚀 Quick Start

### Prerequisites

- Python 3.8 or higher
- NVIDIA GPU with CUDA support (recommended for training)
- Docker and Docker Compose (for containerized deployment)

### Installation

#### Option 1: Local Environment

```bash
# Clone the repository
git clone <repository-url>
cd ai-construction-progress

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

#### Option 2: Docker

```bash
# Build and start the services
docker compose up -d --build

# Access the container
docker compose exec ultralytics-cpu bash
```

### Dataset Setup

1. **Organize Raw Images**
   ```
   datasets/construction_raw_images/
   ├── 10%/
   │   ├── site_photo_1.jpg
   │   └── site_photo_2.jpg
   ├── 15%/
   ├── 20%/
   └── ...
   ```

2. **Annotate Images**
   ```bash
   python annotate.py
   ```
   - Draw bounding boxes around construction elements
   - Select appropriate class ID
   - Use keyboard: `n` (next), `q` (quit), `d` (delete last box)

3. **Split Dataset**
   ```bash
   python split_dataset.py
   ```

## 📚 Usage

### Annotation

The annotation tool supports the following construction elements:

- **0**: Foundation
- **1**: Column
- **2**: Beam
- **3**: Roof
- **4**: Wall
- **5**: Floor

**Controls:**
- **Mouse drag**: Draw bounding box
- **n**: Save annotations and move to next image
- **q**: Save annotations and quit
- **d**: Delete the last bounding box

### Training

Configure training parameters in `configs/training.yaml`, then run:

```bash
python train.py
```

The training script:
- Loads YOLOv8n pretrained model
- Adds custom regression head for progress prediction
- Trains with combined detection and regression losses
- Saves the trained model to `models/construction_progress.pt`

### Inference

To use the trained model for prediction:

```python
from ultralytics import YOLO

# Load trained model
model = YOLO('models/construction_progress.pt')

# Make predictions
results = model('path/to/site/image.jpg')

# Access detections
for result in results:
    boxes = result.boxes  # Detection boxes
    progress = result.progress  # Predicted progress percentage
```

## 📁 Project Structure

```
├── configs/
│   ├── annotation.yaml    # Annotation tool configuration
│   ├── dataset.yaml      # Dataset splitting configuration
│   └── training.yaml     # Training parameters
├── datasets/
│   ├── construction_raw_images/  # Raw images by progress
│   ├── labels/                 # YOLO annotations
│   ├── train/                  # Training split
│   ├── val/                    # Validation split
│   └── test/                   # Test split
├── models/
│   ├── yolov8n.pt            # Pretrained model
│   └── construction_progress.pt  # Trained model
├── memory-bank/               # Project documentation
├── runs/                     # Training outputs
├── annotate.py               # Annotation tool
├── custom_dataset.py         # Dataset loader
├── split_dataset.py          # Dataset splitting
├── train.py                 # Training script
└── data.yaml                # YOLO dataset config
```

## ⚙️ Configuration

### Annotation Config (`configs/annotation.yaml`)

```yaml
image_dir: datasets/construction_raw_images
output_dir: datasets/labels
classes:
  - foundation
  - column
  - beam
  - roof
  - wall
  - floor
```

### Dataset Config (`configs/dataset.yaml`)

```yaml
images_dir: datasets/construction_raw_images
labels_dir: datasets/labels
output_dir: datasets
train_ratio: 0.7
val_ratio: 0.2
test_ratio: 0.1
seed: 42
```

### Training Config (`configs/training.yaml`)

```yaml
data: data.yaml
epochs: 100
imgsz: 640
batch: 16
device: 0
model_path: models/yolov8n.pt
save_path: models/construction_progress.pt
export_format: onnx
```

## 🏗️ Model Architecture

The system uses a custom `YOLOWithProgress` architecture:

```
Input Image
    ↓
YOLOv8 Backbone (Feature Extraction)
    ↓
├── Detection Head (Object Detection)
│   └── Bounding boxes + Class labels
└── Progress Head (Regression)
    └── Completion percentage (0-1)
```

### Key Features

- **Multi-task Learning**: Jointly optimizes detection and regression
- **Progress-aware**: Leverages completion percentage from folder organization
- **Flexible**: Can be extended with additional regression tasks

## 📊 Dataset Information

### Construction Elements
- **Foundation**: Building foundation structures
- **Column**: Vertical support elements
- **Beam**: Horizontal structural elements
- **Roof**: Roofing structures and materials
- **Wall**: Wall construction and finishes
- **Floor**: Flooring and subfloor elements

### Current Dataset Status
- **Coverage**: Images up to 50% completion
- **Organization**: Progress-labeled folders (10%, 15%, 20%, 25%, 30%, 40%, 50%)
- **Format**: YOLO format with progress metadata

### Annotation Format

Annotations are saved in YOLO format with progress metadata:

```
# progress: 15.0
0 0.5 0.5 0.2 0.3
1 0.7 0.8 0.1 0.2
```

Where:
- `# progress: X.X` - Completion percentage
- `class_id x_center y_center width height` - Bounding box (normalized 0-1)

## 🔧 Development

### Code Standards

- **Style**: PEP8 compliant
- **Documentation**: Google-style docstrings
- **Type Hints**: Required for all functions
- **Logging**: DEBUG level with structured logging
- **Paths**: `pathlib` for cross-platform compatibility

### Testing

```bash
# Run unit tests (when implemented)
pytest tests/

# Test annotation tool
python annotate.py

# Test dataset splitting
python split_dataset.py
```

## 🐳 Docker Deployment

### Services

```yaml
services:
  ultralytics-cpu:
    image: ultralytics/ultralytics:latest-cpu
    networks:
      - yolo-network
```

### Commands

```bash
# Build and start
docker compose up -d --build

# Stop services
docker compose down

# View logs
docker compose logs -f

# Execute command in container
docker compose exec ultralytics-cpu <command>
```

## 📈 Performance Considerations

- **GPU Required**: Training requires CUDA-compatible GPU
- **Memory**: ~8GB VRAM recommended for batch size 16
- **Processing Time**: Varies based on image size and complexity
- **Accuracy**: Depends on dataset quality and size

## 🔍 Troubleshooting

### Common Issues

**Out of Memory**
- Reduce batch size in `configs/training.yaml`
- Reduce image size (`imgsz` parameter)

**Poor Detection Accuracy**
- Increase training epochs
- Verify annotation quality
- Check for class imbalance in dataset

**Progress Prediction Inaccurate**
- Ensure progress labels are accurate
- Consider adding more data points
- Verify progress folder organization

## 📝 Notes

- This is a proof-of-concept project
- Current dataset limited to 50% completion
- Model performance improves with more diverse training data
- Progress percentage is estimated based on folder organization
- Real-world deployment would require additional validation

## 🤝 Contributing

Contributions are welcome! Areas for improvement:
- Expand dataset coverage beyond 50%
- Add more construction element classes
- Improve progress regression accuracy
- Add real-time inference capabilities
- Enhance annotation tool with additional features

## 📄 License

[Add your license information here]

## 👥 Contact

[Add contact information]

## 🙏 Acknowledgments

- **Ultralytics**: YOLOv8 framework
- **OpenCV**: Computer vision library
- **PyTorch**: Deep learning framework

---

**Note**: This project is under active development. Features and APIs may change.
