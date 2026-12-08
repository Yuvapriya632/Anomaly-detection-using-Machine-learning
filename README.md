# Anomaly Detection Using Machine Learning

## Project Overview

Anomaly Detection Using Machine Learning is a web-based application developed using Python, Django, and Machine Learning. The application analyzes network traffic data and uses a trained Decision Tree classification model to identify potentially anomalous network activity.

Users can enter network traffic details through a web interface and view the prediction results.

## Project Demo

🎥 **Demo Video:** [Watch Project Demo on YouTube](https://youtu.be/ictZ_RXuC30)

## Dataset

📊 **Kaggle Dataset:** [Anomaly Detection Dataset](https://www.kaggle.com/datasets/yuvashrisankar/anomaly-detection)

## Technologies Used

- Python
- Django
- Scikit-learn
- Pandas
- NumPy
- HTML
- CSS
- JavaScript
- SQLite
- Pickle
- Jupyter Notebook

## Project Structure

```text
Anomaly-Detection-ML/
│
├── backend/
│   ├── Code.ipynb
│   ├── Data.csv
│   └── DT.pkl
│
├── frontend/
│   ├── Anomaly/
│   ├── base/
│   ├── static/
│   │   ├── css/
│   │   └── images/
│   │
│   ├── templates/
│   │   ├── base.html
│   │   ├── home.html
│   │   ├── index.html
│   │   ├── login.html
│   │   ├── logout.html
│   │   ├── result.html
│   │   └── signup.html
│   │
│   ├── db.sqlite3
│   ├── DT.pkl
│   └── manage.py
│
└── README.md
```

## Features

- Machine Learning-based network anomaly detection
- Network traffic feature input
- Decision Tree classification model
- Real-time prediction through Django
- User registration and login
- Prediction results displayed through a web interface
- User-friendly interface

## Machine Learning Model

The project uses a trained Decision Tree classification model saved as `DT.pkl`.

The model uses network traffic features such as:

- Protocol Type
- Service
- Flag
- Source Bytes
- Is Host Login
- Is Guest Login
- Count
- Server Count
- REJ Error Rate
- Server REJ Error Rate
- Same Service Rate

The trained model is integrated into the Django application to generate predictions.

## Installation and Setup

### 1. Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/Anomaly-Detection-ML.git
```

### 2. Navigate to Frontend

```bash
cd Anomaly-Detection-ML/frontend
```

### 3. Create Virtual Environment

```bash
python -m venv venv
```

### 4. Activate Virtual Environment

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install django numpy pandas scipy scikit-learn
```

**Note:** Install compatible package versions matching the environment used to train the saved model.

### 6. Run Database Migrations

```bash
python manage.py migrate
```

### 7. Start Django Server

```bash
python manage.py runserver
```

### 8. Open Application

```text
http://127.0.0.1:8000/
```

## Application Workflow

1. User opens the web application.
2. User enters network traffic details.
3. Input data is passed to the Django backend.
4. The trained Decision Tree model processes the input.
5. Prediction results are displayed on the website.

## Future Enhancements

- Improve model performance.
- Add additional machine learning algorithms.
- Implement interactive data visualizations.
- Deploy the application to a cloud platform.
- Enhance prediction reporting.

## Author

**Yuvapriya S**

AI & ML Engineer

- GitHub: [Yuvapriya632](https://github.com/Yuvapriya632)
- LinkedIn: [yuvapriya-s](https://www.linkedin.com/in/yuvapriya-s/)

---

**Dataset:** [Kaggle – Anomaly Detection](https://www.kaggle.com/datasets/yuvashrisankar/anomaly-detection)

**Project Demo:** [YouTube – Watch Demo](https://youtu.be/ictZ_RXuC30)

*Developed using Python, Django, and Machine Learning.*
