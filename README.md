# DeepECG-Chagas

This project implements and compares different deep learning models for ECG-based Chagas disease classification. The models include CNNLSTM, ViT (Vision Transformer), and HeartGPT architectures.

## Project Structure

```
.
├── data/                  # Data directory
├── models/               # Model implementations and training results
│   ├── CNNLSTM/         # CNNLSTM model results
│   │   └── spec/       # Spectrogram-based CNNLSTM results
│   ├── ViT/            # Vision Transformer results
│   │   └── spec/       # Spectrogram-based ViT results
│   └── HeartGPT/       # HeartGPT model results
│       └── token/      # Token-based HeartGPT results
├── prepare_all_data.py  # Script to prepare all datasets
├── prepare_code15_data.py    # Script for CODE15 dataset preparation
├── prepare_ptbxl_data.py     # Script for PTBXL dataset preparation
├── prepare_samitrop_data.py  # Script for SAMITROP dataset preparation
├── prepare_train_and_val_data.py  # Script for train/val split
├── train_model.py       # Model training script
├── visualize_results.py # Visualization script
├── ecg_datasets.py      # Dataset handling classes
├── helper_code.py       # Utility functions
└── models.py           # Model architecture definitions
```

## Model Comparison Visualization

The `visualize_results.py` script generates interactive visualizations comparing the performance of different models across various metrics:

1. **Training Loss Comparison**: Shows how the training loss evolves over epochs for each model
2. **Validation Accuracy Comparison**: Displays the validation accuracy progression during training
3. **F1 Score Comparison**: Illustrates the F1 score trends across training epochs
4. **Precision-Recall Trade-off**: Shows the relationship between precision and recall for each model
5. **ROC AUC Comparison**: Displays the ROC AUC score progression during training
6. **Best Performance Metrics**: Bar chart comparing the best achieved metrics across models

### How to Generate Visualizations

1. Ensure all required metrics CSV files are present in their respective model directories
2. Run the visualization script:
   ```bash
   python visualize_results.py
   ```
3. Open the generated `model_comparison.html` file in a web browser to view the interactive plots

### Interactive Features

- Hover over data points to see detailed metrics
- Click on legend items to show/hide specific models
- Use the toolbar to zoom, pan, and reset the view
- Export plots as PNG files using the save tool

## Usage

### Data Preparation

Prepare the datasets using the preparation scripts:

```bash
# Prepare all datasets
python prepare_all_data.py

# Or prepare individual datasets
python prepare_code15_data.py
python prepare_ptbxl_data.py
python prepare_samitrop_data.py

# Split data into train/validation sets
python prepare_train_and_val_data.py
```

### Model Training

Train models using the training script:

```bash
python train_model.py --m <model_name> --dt <data_type> [options]

# Examples:
# Train CNNLSTM with spectrogram data
python train_model.py --m CNNLSTM --dt spec --e 50 --lr 0.001

# Train ViT with spectrogram data
python train_model.py --m ViT --dt spec --e 50 --lr 0.001

# Train HeartGPT with tokenized data
python train_model.py --m HeartGPT --dt token --e 50 --lr 0.001

# Enable Weights & Biases logging
python train_model.py --m CNNLSTM --dt spec --wandb
```

Arguments:
- `--m`: Model name (CNNLSTM, ViT, or HeartGPT)
- `--dt`: Data type (raw, spec, or token)
- `--e`: Number of epochs (default: 50)
- `--lr`: Learning rate (default: 0.001)
- `--wandb`: Enable Weights & Biases logging (optional)

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/sowmyaaisrinath/DeepECG-Chagas.git
   cd DeepECG-Chagas
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Dependencies

The project requires:
- Python 3.x
- PyTorch (>=2.0.0)
- NumPy, Pandas
- scikit-learn
- Matplotlib, Seaborn
- Bokeh (for visualization)
- WFDB (for ECG data processing)
- Transformers (Hugging Face)
- Weights & Biases (wandb, optional)

See `requirements.txt` for the complete list of dependencies with versions.

## Data Preparation

The project includes scripts for preparing different ECG datasets:
- CODE15
- PTBXL
- SAMITROP

Each dataset preparation script handles:
- Data loading
- Preprocessing
- Feature extraction
- Train/validation split

## Model Architectures

### CNNLSTM
- Combines Convolutional Neural Networks with LSTM layers
- Processes spectrogram representations of ECG signals

### Vision Transformer (ViT)
- Applies transformer architecture to ECG spectrograms
- Uses self-attention mechanisms for feature extraction

### HeartGPT
- Transformer-based architecture specifically designed for ECG analysis
- Processes tokenized representations of ECG signals
