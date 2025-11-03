# 🛡️ Phishing Website Detection using Machine Learning

## 📘 Overview
Phishing attacks have become one of the most common cyber threats, where malicious websites trick users into revealing personal or financial information. This project aims to build a **Machine Learning-based model** that can accurately detect phishing websites using extracted URL and domain-based features.

The model leverages various classification algorithms and deep learning networks to identify whether a website is **legitimate or phishing**, enhancing user safety and digital trust.

---

## 📂 Dataset
**File:** `urldata.csv`  
The dataset contains multiple features derived from website URLs, such as:
- `URL_Length` – Total length of the URL
- `URL_Depth` – Number of subpages in the URL path
- `Domain_Age` – Age of the website’s domain
- `Web_Traffic` – Popularity of the website
- `Label` – Target variable (0 = Legitimate, 1 = Phishing)

---

## ⚙️ Project Workflow

1. **Data Loading and Preprocessing**
   - Imported dataset using Pandas
   - Dropped irrelevant features like domain names
   - Checked for missing values
   - Split data into training and testing sets (80:20)

2. **Exploratory Data Analysis (EDA)**
   - Visualized feature correlations using **Seaborn heatmaps**
   - Box plots to analyze distributions of features with respect to labels

3. **Model Building**
   Implemented multiple models and tuned hyperparameters using **GridSearchCV**:
   - Support Vector Machine (SVM)
   - Decision Tree Classifier
   - Random Forest Classifier
   - XGBoost Classifier
   - Multi-Layer Perceptron (MLP) using TensorFlow and Keras

4. **Model Evaluation**
   - Compared models based on cross-validation scores
   - Selected **Random Forest** as the best-performing model

5. **Model Saving**
   - Used `joblib` for model serialization to enable reuse

---

## 🧠 Technologies Used
| Category | Tools/Libraries |
|-----------|----------------|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn, XGBoost |
| Deep Learning | TensorFlow, Keras (via SciKeras) |
| Model Tuning | GridSearchCV |
| Deployment Ready | Joblib |

---

## 🚀 Installation & Setup

```bash
# Clone the repository
git clone https://github.com/<your-username>/Phishing-Website-Detection.git
cd Phishing-Website-Detection

# Create a virtual environment (optional)
python -m venv venv
venv\Scripts\activate   # On Windows
source venv/bin/activate   # On macOS/Linux

# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook Phishing_website_Detection.ipynb
```

---

## 📊 Results

| Model | Accuracy (Cross-Validation) | Remarks |
|--------|-----------------------------|----------|
| SVM | Moderate | Sensitive to parameter tuning |
| Decision Tree | Good | Risk of overfitting |
| Random Forest | **Best** | Balanced accuracy and stability |
| XGBoost | Excellent but slower | Useful for large-scale datasets |
| MLP (Keras) | Promising | Requires more epochs for fine-tuning |

✅ **Best Model:** Random Forest Classifier  
✅ **Metric Used:** Accuracy Score (via GridSearchCV)

---

## 📦 Future Improvements
- Expand dataset with live phishing URLs
- Integrate real-time detection via API (Flask/FastAPI)
- Add explainability using SHAP or LIME
- Deploy model as a web-based detection service

---

## 🧑‍💻 Author
**Akshatha Kathyayani**  
🎓 B.Tech in Computer Science (AIML) @ VNR VJIET, Hyderabad  
💡 Passionate about AI, Machine Learning, and Cybersecurity

---

## 📜 License
This project is licensed under the **MIT License** – feel free to use and modify it.
