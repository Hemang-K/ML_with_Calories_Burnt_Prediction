# 🔥 Calories Burnt Prediction using Machine Learning

## 📌 Project Overview

This project predicts the **number of calories burned during physical activity** using Machine Learning. It leverages user demographics and exercise-related features to estimate calorie expenditure with high accuracy.

A **Random Forest Regressor** is trained on structured fitness data, delivering excellent predictive performance on both training and testing datasets.

---

## 🚀 Features

* 📊 Accurate calorie burn prediction
* 🤖 Random Forest Regression model
* 🧹 Data preprocessing and feature engineering
* 📈 High model performance with excellent R² scores
* 📉 Actual vs Predicted visualization
* 📚 Clean and interpretable machine learning workflow
* 🔬 Easy to extend and deploy

---

## 📂 Dataset Description

The project uses two datasets that are merged before training:

* **`calories1.csv`** → Contains calories burned
* **`calories2.csv`** → Contains user and exercise information

### Input Features

* Gender
* Age
* Height
* Weight
* Duration
* Heart Rate
* Body Temperature

### 🎯 Target Variable

* Calories Burned

---

## ⚙️ Data Preprocessing

The following preprocessing steps are performed:

* Merge multiple datasets
* Remove unnecessary columns (`User_ID`)
* Encode categorical variables (`Gender`)
* Check for missing values
* Split data into training and testing sets (80:20)
* Prepare data for model training

---

## 🤖 Machine Learning Model

### Algorithm

* **Random Forest Regressor**

### Why Random Forest?

* Handles non-linear relationships effectively
* Reduces overfitting through ensemble learning
* Works well on structured datasets
* Provides robust and accurate predictions

---

## 📊 Model Performance

### Training Performance

| Metric             |    Score |
| ------------------ | -------: |
| R² Score           |  ~0.9946 |
| Mean Squared Error | Very Low |

### Testing Performance

| Metric             |    Score |
| ------------------ | -------: |
| R² Score           |  ~0.9992 |
| Mean Squared Error | Very Low |

These results demonstrate excellent predictive capability and strong generalization performance.

---

## 📈 Visualizations

The project includes visual analysis such as:

* 📉 Actual vs Predicted Calories
* 📊 Training Data Performance
* 📊 Testing Data Performance

The close alignment of predicted values with actual values indicates high model accuracy.

---

## 🛠️ Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Scikit-learn
* Jupyter Notebook

---

## 📁 Project Structure

```text
Calories_Burnt_Prediction/
│
├── Calories_Burnt_Prediction.ipynb
├── calories1.csv
├── calories2.csv
├── Calories_Modified_Dataset/
├── README.md
└── requirements.txt (optional)
```

---

## ▶️ Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Hemang-K/ML_with_Calories_Burnt_Prediction.git
cd ML_with_Calories_Burnt_Prediction
```

### 2. Install Dependencies

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
Calories_Burnt_Prediction.ipynb
```

and run all cells.

---

## 📋 Workflow

```text
Dataset Collection
        │
        ▼
Data Preprocessing
        │
        ▼
Feature Engineering
        │
        ▼
Train-Test Split
        │
        ▼
Random Forest Training
        │
        ▼
Model Evaluation
        │
        ▼
Prediction & Visualization
```

---

## ✅ Conclusion

This project demonstrates how Machine Learning can accurately estimate calories burned based on physiological and exercise-related features.

The Random Forest Regressor achieves excellent predictive performance, making it suitable for applications in:

* 🏃 Fitness Tracking
* 💪 Health Monitoring
* 📱 Smart Health Applications
* 🩺 Wellness Analytics

---

## 🔮 Future Improvements

* ✅ Cross-validation
* 📊 Feature importance analysis
* 🌐 Flask/Streamlit deployment
* 📱 Real-time prediction interface
* ☁️ Cloud deployment
* 📈 Hyperparameter tuning
* 🔍 Model comparison with XGBoost and LightGBM

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to your branch
5. Open a Pull Request

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Hemang K**

AI/ML Enthusiast • Python Developer • Machine Learning Explorer

---

## ⭐ Support

If you found this project useful:

* ⭐ Star the repository
* 🍴 Fork the project
* 📢 Share it with others
* 💡 Contribute improvements

---

## 📌 Keywords

Machine Learning • Random Forest • Calories Prediction • Regression • Scikit-learn • Python • Data Science • Health Analytics • Fitness AI • Predictive Modeling
