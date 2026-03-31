Bengaluru House Price Prediction 🏠💰
📌 Project Overview
This project is a comprehensive End-to-End Data Science solution designed to predict real estate prices in Bengaluru, India. It leverages a dataset from Kaggle to build a multivariate regression model that estimates property values based on key features like location, square footage, BHK, and number of bathrooms.

The project covers the entire lifecycle: from Exploratory Data Analysis (EDA) and Data Cleaning to Model Deployment.

📂 Repository Structure
Plaintext
├── dataset/
│   └── Bengaluru_House_Data.csv    # Raw CSV data
├── model/
│   ├── banglore_home_prices_model.pickle  # Serialized ML model
│   └── columns.json                # Dictionary of feature columns
├── notebook/
│   └── house_price_prediction.ipynb # Full Data Science pipeline
├── server/
│   ├── util.py                     # Utility functions for prediction
│   └── server.py                   # Flask/FastAPI backend entry point
├── client/
│   ├── app.html                    # Frontend User Interface
│   ├── app.css                     # Styling for UI
│   └── app.js                      # Logic to call the API
└── README.md
🛠️ Tech Stack
Language: Python 3.x

Data Manipulation: Pandas, NumPy

Visualization: Matplotlib, Seaborn

Machine Learning: Scikit-Learn (Linear Regression, Lasso, Decision Tree)

Backend: Flask (for serving the model)

Frontend: HTML, CSS, JavaScript

🧠 Data Engineering Highlights
To achieve high accuracy, the following preprocessing steps were implemented:

Data Cleaning: Handled missing values and inconsistent strings in the size and total_sqft columns.

Feature Engineering: Created a price_per_sqft column to assist in outlier detection.

Dimensionality Reduction: Used "Other" tagging for locations with fewer than 10 data points to prevent high-cardinality issues during One-Hot Encoding.

Outlier Removal: * Removed properties where sqft/bhk < 300.

Removed properties where price_per_sqft was outside the range of (Mean ± Standard Deviation).

Removed instances where a 2 BHK cost more than a 3 BHK in the same area.

📊 Model Evaluation
I used GridSearchCV to find the best performing model among:

Linear Regression: ~82.3% Accuracy (Selected)

Lasso Regression: ~68.7% Accuracy

Decision Tree: ~71.2% Accuracy

🚀 How to Run Locally
1. Clone the repo
Bash
git clone https://github.com/PratyushJaiswal730/Bengaluru_House_Price_Prediction.git
cd Bengaluru_House_Price_Prediction
2. Setup Environment
Bash
pip install -r requirements.txt
3. Start the Server
Navigate to the server folder and run:

Bash
python server/server.py
4. Open the UI
Simply open client/app.html in your browser to interact with the model!

🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

Developed with ❤️ by Pratyush Jaiswal