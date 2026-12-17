# 🛒 Electronics Price Predictor

## 📖 Project Overview
A Flask web application that estimates the price of electronic products in Indian rupees (₹) from their specifications. It covers eight categories: 📷 cameras, 📱 smartphones, 🧊 refrigerators, 💻 laptops, ⌚ smartwatches, 📲 tablets, 📺 televisions and 🧺 washing machines.

## ❓ Problem Statement
Product prices depend on many specifications, which makes it hard to judge what a given configuration should cost.

## 🎯 Objectives
- Estimate prices from product features using machine learning.
- Provide a simple web form for each category, with user signup and login.
- Show every prediction in Indian rupees.

## 🗂️ Dataset Description
| Category | File | Rows |
|---|---|---|
| Camera | `camera_data.csv` | 1,036 |
| Smartphone | `smartphone_data.csv` | 407 |
| Refrigerator | `refrigerator_data.csv` | 11,856 |
| Laptop | `laptop_data.csv` | 598 |
| Smartwatch | `smartwatch_data.csv` | 91 |
| Tablet | `tablet_data.csv` | 177 |
| Television | `television_data.csv` | 279 |
| Washing machine | `washing_machine_data.csv` | 1,056 |

## 📥 Data Collection
The datasets are provided as CSV files in `dataset/`. Their original sources are not documented yet.

## 🧹 Data Cleaning and Preprocessing
- Camera, smartphone and refrigerator prices were converted from US dollars at ₹92.99 per dollar (7 December 2026).
- The refrigerator feature value `None` is kept as text rather than treated as missing.
- Categorical values are encoded inside the model pipelines.

## 📊 Exploratory Data Analysis (EDA)
No EDA notebook is included in this repository yet.

## ⚙️ Feature Engineering
The models use product specifications such as brand, RAM, storage, capacity and screen or camera details. Categorical features are one-hot encoded.

## 🤖 Model Building
- **Linear Regression** for seven categories.
- **Random Forest Regressor** for smartwatches.

The camera, smartphone and refrigerator models predict in US dollars; the app converts their output to rupees.

## 📏 Model Evaluation
5-fold cross-validation, refitting each saved pipeline on the current datasets. R² closer to 1 is better.

| Category | R² | Median error (₹) |
|---|---|---|
| Washing machine | 1.00* | about 0* |
| Smartphone | 0.71 | 3,748 |
| Laptop | 0.69 | 9,439 |
| Television | 0.57 | 4,437 |
| Tablet | 0.51 | 7,653 |
| Camera | 0.26 | 17,386 |
| Smartwatch | 0.08 | 6,224 |
| Refrigerator | 0.00 | 41,792 |

\* Not a real accuracy figure: the 1,056 rows contain only 33 different entries, so the same machines appear in both training and testing.

## 🔍 Results and Findings
- Smartphone and laptop estimates are the most useful.
- The refrigerator features show no predictive relationship with price, so those estimates are not reliable.
- Camera and smartwatch estimates are weak.

## ✅ Conclusion
The project demonstrates a complete path from datasets to a working web app. Prediction quality varies widely by category, so results are rough estimates only.

## 🚀 Future Improvements
- Collect more and better documented data.
- Remove the repeated washing machine rows and re-evaluate.
- Add EDA and training notebooks.
- Compare more algorithms.

## 🛠️ Technologies and Libraries Used
🐍 Python · Flask · Flask-SQLAlchemy · Flask-WTF · bcrypt · pandas · NumPy · scikit-learn 1.2.1 · SQLite · HTML · CSS · JavaScript

## 📁 Project Folder Structure
```
electronics-price-predictor/
├── dataset/      # CSV files
├── models/       # trained .pkl models
├── static/       # CSS, JavaScript, images, video
├── templates/    # HTML pages
├── main.py       # main application
└── README.md
```

## 💾 Installation and Setup
Requires Python 3.11 or older.
```bash
git clone https://github.com/sanikadshinde264/electronics-price-predictor.git
cd electronics-price-predictor
python -m venv venv
venv\Scripts\activate
pip install flask flask-sqlalchemy flask-wtf bcrypt scikit-learn==1.2.1 "numpy<2" "pandas<2.2"
```

## ▶️ How to Run the Project
```bash
python main.py
```
Then open http://127.0.0.1:5000 in your browser.

## 👩‍💻 Author
Sanika Shinde

* 📧 Email: sanikadeepakshinde@gmail.com
* 💼 LinkedIn: [linkedin.com/in/sanikadshinde264](https://www.linkedin.com/in/sanikadshinde264)
* 🐙 GitHub: [github.com/sanikadshinde264](https://github.com/sanikadshinde264)

---

⭐ Thank you for visiting my repository!
