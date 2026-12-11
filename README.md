# ❤️ AI Heart Disease Prediction System

A machine learning-powered heart disease risk prediction system that analyzes clinical health parameters and estimates the probability of heart disease. The application combines a **Random Forest machine learning model** with a Flask web application to provide interactive risk analysis, historical tracking, explainability insights, and downloadable PDF reports.

## 🌐 Project Overview

The AI Heart Disease Prediction System is a full-stack web application designed to support early cardiovascular risk awareness through machine learning and interactive health analytics.

Users can securely create an account, enter relevant health information, and receive a model-generated risk estimate. The system presents the prediction through a modern dashboard with risk probability, feature-importance insights, historical charts, what-if simulation, and a downloadable PDF report.

The application uses the UCI Heart Disease dataset and a Random Forest Classifier trained on 13 clinical attributes.

> **Note:** This project is developed for educational and research purposes. It is not a medical diagnostic tool and cannot replace professional medical advice.

## 🚀 Features

### Core Capabilities

- **AI-Based Prediction:** Machine learning-based heart disease risk estimation.
- **Risk Probability:** Displays predicted probability and risk category.
- **Secure Authentication:** User registration, login, session management, and password reset workflow.
- **Interactive Dashboard:** Modern dashboard with health insights and visual analytics.
- **Prediction History:** Stores previous prediction records for historical tracking.
- **Explainable AI Insights:** Feature-importance visualization and prediction-related insights.
- **What-If Simulation:** Explore how changing selected health parameters may affect the model's estimated output.
- **PDF Report Generation:** Downloadable report containing prediction results and health-related information.
- **Health Recommendations:** Lifestyle guidance and follow-up suggestions.
- **Responsive Interface:** Modern dark-themed interface with interactive charts and visual feedback.
- **Input Validation:** Validates submitted health parameters and provides range guidance.

### Prediction Analysis

✅ Age and clinical parameter analysis  
✅ Chest pain and ECG-related input analysis  
✅ Blood pressure and cholesterol input analysis  
✅ Maximum heart rate and exercise-induced angina analysis  
✅ ST depression and slope attribute analysis  
✅ Risk probability calculation  
✅ Historical prediction tracking  
✅ Feature-importance visualization

## 🏗️ Architecture

### Frontend

- **HTML5/CSS3/JavaScript:** Modern, responsive user interface.
- **Interactive Dashboard:** Displays prediction results, health insights, and historical data.
- **Chart.js:** Visualizes prediction history and feature importance.
- **Authentication Interface:** Login, signup, and password reset screens.
- **Dynamic Forms:** Guided clinical input controls, sliders, tooltips, and validation feedback.

### Backend

- **Python/Flask:** Main web application and REST-style route handling.
- **ML Prediction Engine:** Loads the trained Random Forest model and processes clinical inputs.
- **SQLite Database:** Stores user accounts, password-reset records, and prediction history.
- **Authentication Management:** Session-based access control and password hashing.
- **PDF Report Generator:** Creates downloadable prediction summaries.

### Machine Learning

- **Scikit-learn:** Model training and prediction.
- **Random Forest Classifier:** Classification algorithm used for heart disease prediction.
- **Pandas:** Dataset handling and data processing.
- **Pickle:** Stores the trained model artifact for application use.

## 📊 Machine Learning Model

The system uses a supervised machine learning approach based on the UCI Heart Disease dataset.

### Dataset Information

| Parameter | Details |
|---|---|
| Dataset | UCI Heart Disease Dataset |
| Total Records | 303 |
| Predictive Features | 13 |
| Target Variable | Binary heart disease classification |
| Algorithm | Random Forest Classifier |
| Train-Test Split | 80:20 |
| Reported Test Accuracy | 83.61% |

### Input Features

The model analyzes the following 13 clinical attributes:

1. `age` - Age of the patient
2. `sex` - Sex value encoded in the dataset
3. `cp` - Chest pain type
4. `trestbps` - Resting blood pressure
5. `chol` - Serum cholesterol
6. `fbs` - Fasting blood sugar
7. `restecg` - Resting electrocardiographic result
8. `thalach` - Maximum heart rate achieved
9. `exang` - Exercise-induced angina
10. `oldpeak` - ST depression induced by exercise
11. `slope` - Slope of the peak exercise ST segment
12. `ca` - Number of major vessels
13. `thal` - Thalassemia-related dataset attribute

### Model Processing

1. Collect clinical attributes from the user.
2. Validate and prepare the input data.
3. Pass the prepared features to the trained Random Forest Classifier.
4. Generate the prediction and probability output.
5. Convert the probability into a percentage and display the corresponding risk category.
6. Store the successful prediction for historical tracking.

### Performance Metrics

| Metric | Reported Result |
|---|---|
| Test Accuracy | 83.61% |
| Dataset Size | 303 records |
| Input Features | 13 |
| Train-Test Split | 80:20 |

The accuracy above is the result reported by the current training script on its selected test split. It should not be interpreted as clinical diagnostic accuracy or guaranteed performance on new patient populations.

## 🗄️ Database

The application uses SQLite for persistent storage.

### Main Database Tables

**1. Users**
- Stores registered user information.
- Maintains unique mobile numbers and hashed passwords.
- Stores account creation and update timestamps.

**2. Password Resets**
- Stores password-reset codes.
- Maintains code expiration timestamps.
- Supports the password reset workflow.

**3. Predictions**
- Stores prediction probability and risk category.
- Links each prediction to the authenticated user.
- Stores selected clinical input values and prediction timestamps.

## 📦 Installation

### Prerequisites

- Python 3.x
- pip (Python package manager)
- Git
- Modern web browser

### Setup

**1. Clone the repository:**

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd AI-Heart-Disease-Prediction-System
```

Replace `<YOUR_GITHUB_REPOSITORY_URL>` with your actual GitHub repository URL.

**2. Create a virtual environment:**

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Activate it on macOS/Linux:

```bash
source venv/bin/activate
```

**3. Install dependencies:**

```bash
pip install Flask pandas scikit-learn
```

If a `requirements.txt` file is available in the repository, install the complete project dependencies with:

```bash
pip install -r requirements.txt
```

Make sure any additional packages used by your PDF-generation implementation are included in the dependency list.

**4. Prepare the machine learning model:**

If the trained model file is not already available, run:

```bash
python train_model.py
```

This executes the training script and generates the model artifact. Ensure the generated file is named and located as expected by `app.py`.

## ▶️ Start the Application

Run the Flask application:

```bash
python app.py
```

Open the local application address shown in your terminal. With the standard Flask development configuration, it is usually:

```text
http://127.0.0.1:5000
```

The actual address and port depend on the configuration in `app.py`.

## 🎯 Usage

### User Authentication

1. Open the application in your browser.
2. Create a new account using the signup page.
3. Log in using your registered credentials.
4. Access the protected prediction dashboard.

### Heart Disease Prediction

1. Open the patient health input form.
2. Enter the required clinical parameters.
3. Review the entered values and submit the form.
4. The backend validates the input and runs the trained ML model.
5. View the predicted probability and risk category on the dashboard.

### Dashboard Analysis

After prediction, explore the available dashboard features:

- View the prediction summary and risk probability.
- Review feature-importance insights.
- Explore historical prediction charts.
- Use the what-if simulation to examine hypothetical changes in model output.
- Review the displayed health guidance and follow-up suggestions.

### Download PDF Report

After a successful prediction:

1. Use the PDF report option on the dashboard.
2. Generate the report.
3. Download the report for personal reference or discussion with a healthcare professional.

## 🔧 Application Routes

The project report identifies the following application routes:

| Route | Purpose |
|---|---|
| `/predict` | Accepts submitted health data and returns prediction results. |
| `/report/pdf` | Generates the downloadable PDF report. |

Authentication, dashboard, and history functionality are also handled through Flask routes in `app.py`. Refer to the source code for their exact route paths and request formats.

## 🔐 Security Features

- Session-based authentication.
- Protected dashboard and prediction workflow.
- Password hashing using PBKDF2-HMAC-SHA256.
- Password strength validation.
- Mobile number validation.
- Time-limited password reset codes.
- Backend validation for prediction inputs.
- User-linked prediction history.

## 📊 Dashboard and Reporting

The application brings together prediction outputs and supporting information in one dashboard:

- Risk probability and risk category.
- Model confidence-related information.
- Feature-importance visualization.
- Historical prediction trend chart.
- What-if simulation.
- Lifestyle recommendations and follow-up guidance.
- Downloadable PDF report.

## 🛠️ Technologies

| Component | Technology |
|---|---|
| Programming Language | Python |
| Backend Framework | Flask |
| Machine Learning | Scikit-learn |
| ML Algorithm | Random Forest Classifier |
| Data Processing | Pandas |
| Database | SQLite |
| Frontend | HTML5, CSS3, JavaScript |
| Visualization | Chart.js |
| Model Serialization | Pickle |

## 📁 Project Structure

```text
AI-Heart-Disease-Prediction-System/
│
├── app.py
├── train_model.py
├── dataset.csv
├── heart_disease_model.pkl
│
├── templates/
│   ├── auth.html
│   └── index.html
│
├── static/
│   ├── auth.css
│   ├── auth.js
│   ├── styles.css
│   └── script.js
│
└── docs/
    └── AI_Heart_Disease_Project_Report.pdf
```

The structure above lists the main files documented for this project. Adjust it to match the files committed in your repository.

## 🧪 Testing and Validation

The project was checked through functional testing, input validation, route checks, database verification, and browser-based testing.

Examples of validation include:

- Invalid mobile numbers and weak passwords are rejected during signup.
- Incorrect login credentials are rejected.
- Protected routes require an authenticated session.
- Missing or invalid prediction inputs are handled.
- Prediction history is updated after successful prediction.
- PDF generation is available after a valid prediction.

Syntax checks used during development:

```bash
python -m py_compile app.py
node --check static/script.js
node --check static/auth.js
```

## 🚀 Future Improvements

- Add more extensive model evaluation using precision, recall, F1-score, ROC-AUC, and confusion matrix.
- Validate the model using larger and more diverse datasets.
- Improve model explainability and probability calibration.
- Add automated unit and integration testing.
- Strengthen production deployment and security configuration.
- Improve accessibility and multilingual support.
- Expand dashboard analytics and reporting capabilities.
- Review health-related guidance with qualified healthcare professionals.

## ⚠️ Limitations

- The model uses a dataset of 303 records, which may limit generalization.
- The reported accuracy comes from one selected train-test split.
- Model predictions may not generalize to all populations or clinical settings.
- Feature importance describes model behavior and does not establish medical causation.
- What-if analysis is a simulation, not a prediction of guaranteed health outcomes.
- The application is not clinically validated as a diagnostic system.

## 📝 License

Add your chosen license file (for example, `LICENSE`) to the repository before describing the project as open source under a specific license.

## 🤝 Contributing

Contributions are welcome! If you would like to improve the AI Heart Disease Prediction System, fix bugs, enhance the user interface, or add new features, feel free to contribute.

### How to Contribute

1. **Fork** this repository.
2. **Clone** your fork:
   ```bash
   git clone https://github.com/your-username/AI-Heart-Disease-Prediction.git
   ```
3. **Create a new branch:**
   ```bash
   git checkout -b feature/your-feature-name
   ```
4. Make your changes and test them properly.
5. **Commit your changes:**
   ```bash
   git commit -m "Add: describe your changes"
   ```
6. **Push your branch:**
   ```bash
   git push origin feature/your-feature-name
   ```
7. Open a **Pull Request** with a clear description of your changes.

### Contribution Guidelines

- Write clean, readable, and maintainable code.
- Follow the existing project structure and coding style.
- Test your changes before submitting a pull request.
- Clearly describe bug fixes and new features.
- Do not include sensitive information, credentials, or personal data.
- Avoid making unsupported medical or diagnostic claims.

For major changes, please open an issue first to discuss what you would like to change.

Thank you for helping improve this project! ❤️

## 📚 References

- [UCI Machine Learning Repository - Heart Disease Dataset](https://archive.ics.uci.edu/dataset/45/heart+disease)
- [Flask Documentation](https://flask.palletsprojects.com/)
- [Scikit-learn RandomForestClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)
- [Pandas Documentation](https://pandas.pydata.org/)
- [SQLite Documentation](https://www.sqlite.org/docs.html)
- [Chart.js Documentation](https://www.chartjs.org/docs/latest/)

## 📧 Support

For questions, suggestions, or issues, please use the **Issues** section of this GitHub repository.

## ⭐ Show Your Support

If you find this project useful for learning about machine learning, healthcare analytics, or full-stack development, consider giving the repository a ⭐ on GitHub!

---

**Built with ❤️ using Python, Machine Learning, and Web Technologies.**

**Author:** Devansh Patel

**License** This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
Copyright (c) 2026 Devansh Patel

**Project:** AI Heart Disease Prediction System
