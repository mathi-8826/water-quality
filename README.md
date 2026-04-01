# Water Quality Prediction using Deep Learning

A machine learning project that uses deep learning models to predict water quality metrics using various physicochemical parameters.

## 📋 Project Overview

This project implements two deep learning models:
1. **Regression Model**: Predicts the Water Quality Index (WQI) - a continuous numerical value
2. **Classification Model**: Classifies water quality into categories (e.g., Excellent, Good, Poor, etc.)

## 🎯 Features

- Data preprocessing and handling missing values
- Feature scaling using StandardScaler
- Deep Neural Network for regression (WQI prediction)
- Deep Neural Network for multi-class classification
- Comprehensive model evaluation with metrics
- Visualization of training progress and results

## 📊 Dataset

The project uses a water quality dataset (`water_quality.csv`) with the following features:

**Input Features:**
- pH - Acidity/alkalinity level
- EC - Electrical Conductivity
- CO3 - Carbonate concentration
- HCO3 - Bicarbonate concentration
- Cl - Chloride concentration
- SO4 - Sulfate concentration
- NO3 - Nitrate concentration
- TH - Total Hardness
- Ca - Calcium concentration
- Mg - Magnesium concentration
- Na - Sodium concentration
- K - Potassium concentration
- F - Fluoride concentration
- TDS - Total Dissolved Solids

**Target Variables:**
- WQI - Water Quality Index (for regression)
- Water Quality Classification - Categorical classification

## 🛠️ Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager

### Setup Instructions

1. Clone or download this repository

2. Install required dependencies:
```bash
pip install -r requirements.txt
```

## 🚀 Usage

### Running the Jupyter Notebook

1. Launch Jupyter Notebook:
```bash
jupyter notebook
```

2. Open `water_quality_prediction.ipynb` in your browser

3. Run all cells sequentially to:
   - Load and explore the data
   - Preprocess features
   - Train both models
   - Evaluate performance
   - Visualize results

### Expected Outputs

**Regression Model:**
- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)
- R² Score
- Training and validation loss plots

**Classification Model:**
- Accuracy Score
- Classification Report (Precision, Recall, F1-Score)
- Confusion Matrix
- Training and validation accuracy plots

## 📦 Project Structure

```
.
├── water_quality.csv                    # Dataset
├── water_quality_prediction.ipynb       # Main notebook
├── requirements.txt                     # Python dependencies
└── README.md                           # Project documentation
```

## 🧠 Model Architecture

### Regression Model
- Input Layer: 14 features
- Hidden Layer 1: 64 neurons (ReLU activation)
- Hidden Layer 2: 32 neurons (ReLU activation)
- Hidden Layer 3: 16 neurons (ReLU activation)
- Output Layer: 1 neuron (linear activation)
- Optimizer: Adam (learning_rate=0.001)
- Loss Function: Mean Squared Error (MSE)

### Classification Model
- Input Layer: 14 features
- Hidden Layer 1: 64 neurons (ReLU activation)
- Hidden Layer 2: 32 neurons (ReLU activation)
- Hidden Layer 3: 16 neurons (ReLU activation)
- Output Layer: N neurons (softmax activation, N = number of classes)
- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy

## 📈 Training Configuration

- Train/Test Split: 80/20
- Validation Split: 20% of training data
- Epochs: 50
- Batch Size: 32
- Random Seed: 42 (for reproducibility)

## 🔍 Key Technologies

- **TensorFlow/Keras**: Deep learning framework
- **Scikit-learn**: Data preprocessing, model evaluation
- **Pandas**: Data manipulation
- **NumPy**: Numerical computations
- **Matplotlib/Seaborn**: Data visualization

## 📊 Model Evaluation Metrics

### Regression Metrics
- **MSE (Mean Squared Error)**: Average squared difference between predictions and actual values
- **MAE (Mean Absolute Error)**: Average absolute difference between predictions and actual values
- **R² Score**: Proportion of variance explained by the model

### Classification Metrics
- **Accuracy**: Overall correct predictions
- **Precision**: Accuracy of positive predictions
- **Recall**: Coverage of actual positive cases
- **F1-Score**: Harmonic mean of precision and recall

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests

## 📝 License

This project is open source and available for educational purposes.

## ⚠️ Notes

- Ensure the dataset file `water_quality.csv` is in the same directory as the notebook
- The notebook handles missing values by filling with the mean of each feature
- Models are trained from scratch each time the notebook is run
- For production use, consider saving trained models using `model.save()`

## 🎓 Learning Outcomes

This project demonstrates:
- End-to-end machine learning pipeline
- Deep learning for both regression and classification tasks
- Data preprocessing and feature engineering
- Model evaluation and interpretation
- Best practices in ML project organization

---

**Note**: Make sure you have sufficient computational resources. Training may take several minutes depending on your hardware.