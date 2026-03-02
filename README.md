# Maternal Health Risk Prediction System

## Overview

This project is an AI-powered **Maternal Health Risk Prediction System** that uses advanced machine learning techniques, including LSTM (Long Short-Term Memory) neural networks, to predict maternal health risks during pregnancy and postpartum. The system provides healthcare professionals with a data-driven decision support tool to identify high-risk pregnancies and enable early intervention.

## Features

### 🎯 Core Functionality
- **Risk Level Classification**: Predicts three risk categories - Low, Medium, and High
- **Multiple ML Algorithms**: 
  - LSTM (Long Short-Term Memory) Neural Networks
  - Random Forest Classifier
  - Gradient Boosting Classifier
  - Extra Trees Classifier
  - Stacking Classifier
- **Data Balancing**: SMOTE (Synthetic Minority Over-sampling Technique) for handling imbalanced datasets
- **Interactive GUI**: User-friendly Tkinter-based desktop interface
- **Real-time Predictions**: Quick inference on new maternal health data
- **Performance Metrics**: Accuracy, Precision, Recall, and F1-Score evaluation
- **Visualization**: ROC curves, confusion matrices, and count plots

### 🗄️ Database Integration
- MySQL database for user authentication and data management
- Role-based access control (Admin, User, Manager)
- Secure data storage and retrieval

## Project Structure

```
A21 LSTM Maternal Healthcare/
├── main.py                           # Main application file with Tkinter GUI
├── requirements.txt                  # Python dependencies
├── DB.txt                           # Database schema and setup
├── Batch A21 Maternal health Dataset.csv  # Training dataset
├── Test.csv                         # Test dataset
├── prediction_results.csv           # Prediction output results
├── model/
│   ├── lstm_model.h5               # Trained LSTM model (HDF5 format)
│   └── lstm_model.keras            # Trained LSTM model (Keras format)
├── BG_image/                        # GUI background images
│   ├── cute-pregnant-woman.webp
│   └── emotion-recognition-using-Azure-Cognitive.png
└── Untitled.ipynb                  # Jupyter notebook for exploration
```

## Installation

### Prerequisites
- Python 3.7 or higher
- MySQL Server
- pip (Python package manager)

### Step 1: Clone the Repository
```bash
git clone https://github.com/Dipikalakwale24/LSTM-Maternal-Healthcare.git
cd LSTM-Maternal-Healthcare
```

### Step 2: Create Virtual Environment (Optional but Recommended)
```bash
python -m venv venv
# On Windows
venv\Scripts\activate
# On macOS/Linux
source venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Install Additional Requirements
```bash
# TensorFlow for LSTM
pip install tensorflow

# PyMySQL for database
pip install pymysql

# PIL for image processing
pip install Pillow

# Scikit-learn extensions
pip install imbalanced-learn
```

### Step 5: Setup Database
1. Open MySQL Server
2. Execute the SQL commands from `DB.txt`:
```sql
CREATE DATABASE sparse_db;
USE sparse_db;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(50) NOT NULL,
    role ENUM('Admin', 'User', 'Manager') NOT NULL
);
```

## Usage

### Running the Application
```bash
python main.py
```

This will launch the Tkinter GUI with the following options:

1. **Upload Dataset**: Load maternal health data from CSV files
2. **Preprocess Dataset**: Clean and prepare data using SMOTE balancing
3. **Train Models**: Train various ML and LSTM models
4. **Test Models**: Evaluate model performance on test data
5. **Generate Predictions**: Make predictions on new maternal health records

### Dataset Format

The input dataset should be CSV format with the following columns:
- **Age**: Maternal age
- **SystolicBP**: Systolic blood pressure
- **DiastolicBP**: Diastolic blood pressure
- **BloodSugar**: Blood sugar level
- **BodyTemp**: Body temperature
- **HeartRate**: Heart rate
- **RiskLevel**: Target variable (Low, Medium, High) - required for training

Example:
```csv
Age,SystolicBP,DiastolicBP,BloodSugar,BodyTemp,HeartRate,RiskLevel
25,120,80,6.5,98.6,72,Low
35,130,95,7.2,99.1,85,Medium
```

## Machine Learning Models

### 1. LSTM Neural Network
- **Architecture**: Sequential model with LSTM layers and dense layers
- **Purpose**: Capture temporal patterns in maternal health data
- **Benefits**: Excellent for sequential data and complex patterns
- **Output**: Saved as `lstm_model.h5` and `lstm_model.keras`

### 2. Random Forest
- **Type**: Ensemble classifier
- **Benefits**: Handles non-linear relationships, provides feature importance
- **Performance**: Fast inference, high accuracy

### 3. Gradient Boosting
- **Type**: Boosting algorithm
- **Benefits**: Sequential tree building for improved accuracy
- **Performance**: Generally higher accuracy than individual models

### 4. Extra Trees (Extremely Randomized Trees)
- **Type**: Ensemble classifier
- **Benefits**: Faster training, good for high-dimensional data
- **Performance**: Reduced overfitting risk

### 5. Stacking Classifier
- **Type**: Meta-learner ensemble
- **Benefits**: Combines multiple models for improved predictions
- **Base Models**: Random Forest, Gradient Boosting, Extra Trees

## Data Preprocessing

### Key Steps:
1. **Missing Value Handling**: Removal of rows with missing values
2. **Label Encoding**: Conversion of categorical variables to numerical
3. **SMOTE Balancing**: Synthetic generation of minority class samples
4. **Train-Test Split**: 80-20 split for model evaluation
5. **Feature Scaling**: Normalization of numeric features (when applicable)

## Model Evaluation Metrics

The system evaluates models using:
- **Accuracy**: Overall correctness of predictions
- **Precision**: Correctness of positive predictions
- **Recall**: Coverage of actual positive cases
- **F1-Score**: Harmonic mean of precision and recall
- **ROC-AUC**: Area under the receiver operating characteristic curve
- **Confusion Matrix**: True/False positives and negatives

## Results

Prediction results are saved to `prediction_results.csv` containing:
- Input features
- Predicted risk level
- Prediction probability/scores
- Model used for prediction

## User Authentication

The system includes role-based access:
- **Admin**: Full access to all features
- **User**: Limited access to predictions
- **Manager**: Access to reports and analytics

Credentials are stored in the MySQL database with password protection.

## Technologies Used

| Technology | Purpose |
|-----------|---------|
| **Python** | Programming language |
| **TensorFlow/Keras** | Deep learning and LSTM implementation |
| **Scikit-learn** | Machine learning algorithms |
| **Pandas** | Data manipulation and analysis |
| **NumPy** | Numerical computations |
| **Matplotlib/Seaborn** | Data visualization |
| **Tkinter** | GUI development |
| **MySQL** | Database management |
| **Imbalanced-learn** | SMOTE implementation |
| **PIL** | Image processing |

## Dependencies

See `requirements.txt` for complete list:
```
imbalanced_learn==0.7.0
matplotlib==3.5.3
numpy==1.21.6
pandas==1.3.5
scikit_learn==1.0.2
seaborn==0.13.2
tensorflow
pymysql
Pillow
```

## File Descriptions

| File | Description |
|------|-------------|
| `main.py` | Main application with GUI, model training, and prediction logic |
| `requirements.txt` | Python package dependencies |
| `DB.txt` | MySQL database schema |
| `Batch A21 Maternal health Dataset.csv` | Complete training dataset |
| `Test.csv` | Test dataset for model evaluation |
| `prediction_results.csv` | Output file with predictions |
| `lstm_model.h5` | Trained LSTM model in HDF5 format |
| `lstm_model.keras` | Trained LSTM model in Keras format |
| `Untitled.ipynb` | Jupyter notebook for data exploration |
| `BG_image/` | Background images for GUI |

## System Architecture

```
┌─────────────────────────────────────────┐
│         GUI Interface (Tkinter)         │
├─────────────────────────────────────────┤
│   Dataset Upload → Preprocessing        │
│   Model Training → Model Evaluation     │
│   Predictions → Results Export          │
├─────────────────────────────────────────┤
│   Machine Learning Models               │
│  (LSTM, RF, GB, ET, Stacking)          │
├─────────────────────────────────────────┤
│   MySQL Database (User Management)      │
└─────────────────────────────────────────┘
```

## Performance Considerations

- **LSTM models**: Best for capturing temporal patterns; requires more computational resources
- **Random Forest/Extra Trees**: Fast training and inference; good baseline models
- **Gradient Boosting**: Slower but often achieves best accuracy
- **Stacking**: Combines strengths of multiple models for robust predictions

## Limitations & Future Improvements

### Current Limitations:
- Fixed dataset schema - requires manual updates for new features
- Single prediction mode at a time (batch processing could be added)
- Limited to health metrics specified in the dataset

### Future Enhancements:
- Web-based interface for broader accessibility
- Batch prediction capability for multiple cases
- Integration with electronic health records (EHR)
- Mobile application for healthcare professionals
- Real-time data streaming from IoT devices
- Explainable AI (XAI) for model interpretability
- Multi-language support
- Cloud deployment for scalability
- Advanced visualization dashboards

## Troubleshooting

### Issue: MySQL Connection Error
- Ensure MySQL server is running
- Verify database credentials in the code
- Check if `users` table exists in `sparse_db` database

### Issue: Model File Not Found
- Verify `lstm_model.h5` and `lstm_model.keras` exist in the `model/` folder
- Retrain models if files are missing

### Issue: Missing Dependencies
- Run: `pip install -r requirements.txt`
- Install missing packages: `pip install tensorflow pymysql Pillow imbalanced-learn`

### Issue: GUI Not Displaying Images
- Verify image files exist in `BG_image/` folder
- Check image file paths in code

## Dataset Attribution

The dataset used for this project contains maternal health indicators including:
- Age
- Systolic/Diastolic Blood Pressure
- Blood Sugar Level
- Body Temperature
- Heart Rate
- Risk Level Classification

## License

This project is open-source and available for educational and research purposes.

## Contributing

Contributions are welcome! Please follow these steps:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -m 'Add YourFeature'`)
4. Push to the branch (`git push origin feature/YourFeature`)
5. Open a Pull Request

## Contact & Support

For issues, questions, or suggestions:
- GitHub: [Dipikalakwale24/LSTM-Maternal-Healthcare](https://github.com/Dipikalakwale24/LSTM-Maternal-Healthcare)
- Create an Issue in the repository for bug reports and feature requests

## Disclaimer

⚠️ **Important**: This system is intended as a **decision support tool** and not as a replacement for professional medical diagnosis. Always consult with qualified healthcare professionals for maternal health decisions.

## Acknowledgments

- TensorFlow/Keras team for deep learning framework
- Scikit-learn community for ML algorithms
- The healthcare community for maternal health insights
- All contributors and testers

---

**Last Updated**: March 2, 2026
**Version**: 1.0.0
