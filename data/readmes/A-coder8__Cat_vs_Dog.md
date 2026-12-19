# cat and dog classifier
-  deep learning model that classifies images of dogs and cats.

## Features
- Deep Learning
- TensorFlow / Keras
- image_dataset_from_directory()
- NumPy
- Matplotlib
- Jupyter Notebook
  
## Dataset
- Microsoft Cats vs Dogs Dataset
- Classes: Cat, Dog
- Approximately 23,000 images
- for download dataset [Click here to download the dataset](https://mega.nz/file/xngz3TaR#cy8wBgQOadd2UgwGU4lGEJNYVvzOQAFuN-DjHqjL5Oo)

## Model Architecture
| Layer | Configuration | Activation / Function |
|---|---|---|
| Input | 120 × 120 × 3 | — |
| Rescaling | 1./255 | Normalization |
| Data Augmentation | Custom | Data Augmentation |
| Conv2D | 32 filters, 3×3 | ReLU |
| MaxPooling2D | 2×2 | Max Pooling |
| Conv2D | 64 filters, 3×3 | ReLU |
| Conv2D | 128 filters, 3×3 | ReLU |
| MaxPooling2D | 2×2 | Max Pooling |
| Conv2D | 256 filters, 3×3 | ReLU |
| GlobalAveragePooling2D | — | Global Average Pooling |
| Dense | 128 units | ReLU |
| Dropout | 0.3 | Regularization |
| Dense | 2 units | Output |

## Installation

```bash
pip install tensorflow numpy matplotlib jupyter
```

## Usage

```bash
jupyter notebook
```

**Note:** The dataset is provided as a ZIP file. Extract it before running the project.
