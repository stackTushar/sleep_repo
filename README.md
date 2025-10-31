# Sleep Genius AI 🌙

A comprehensive AI-powered sleep analysis and optimization application built with Streamlit and machine learning.

## 🌟 Features

- **AI-Powered Sleep Analysis**: Uses multiple machine learning models (KMeans, XGBoost, Random Forest, Gradient Boosting) to analyze sleep patterns
- **Personalized Recommendations**: Get custom sleep plans based on your lifestyle data
- **Interactive Dashboard**: Beautiful visualizations and analytics
- **Sleep Chronotype Detection**: Identify if you're an Early Riser, Night Owl, or Balanced sleeper
- **Relaxation Audio**: Built-in healing frequency sounds for better sleep
- **Data Export**: Export your sleep data and recommendations

## 🚀 Quick Start

### Prerequisites

- Python 3.10+
- pip package manager

### Installation

1. Clone the repository:
```bash
git clone https://github.com/stackTushar/sleep_repo.git
cd sleep_repo
```

2. Install required packages:
```bash
pip install -r requirements.txt
```

3. Run the application:
```bash
streamlit run sleep_pattern.py
```

4. Open your browser and go to `http://localhost:8501`

## 📊 Dataset

The application uses the Sleep Health and Lifestyle Dataset containing:
- 375 records of sleep and lifestyle data
- Features: Age, Gender, Occupation, Sleep Duration, Quality of Sleep, Physical Activity, Stress Level, BMI, Blood Pressure, Heart Rate, Daily Steps, Sleep Disorders

## 🤖 Machine Learning Models

- **KMeans Clustering**: Groups users into 5 sleep profile clusters
- **Logistic Regression**: Classifies sleep risk levels
- **XGBoost Classifier**: Advanced gradient boosting for sleep disorder prediction
- **Random Forest**: Predicts sleep duration and mood scores
- **Gradient Boosting**: Ensemble learning for improved accuracy

## 🎯 Application Tabs

1. **Sleep Plan**: Generate personalized sleep recommendations
2. **Analytics**: View trends and important factors affecting sleep
3. **Sleep Science**: Learn about sleep stages and patterns
4. **Settings**: Customize themes and export data

## 📋 Requirements

```
streamlit>=1.28.0
pandas>=1.5.0
numpy>=1.21.0
scikit-learn>=1.3.0
xgboost>=1.7.0
plotly>=5.15.0
streamlit-autorefresh>=0.0.1
streamlit-player>=0.1.5
```

## 🛠️ Technical Details

- **Framework**: Streamlit for web interface
- **ML Libraries**: scikit-learn, XGBoost
- **Visualization**: Plotly for interactive charts
- **Data Processing**: Pandas, NumPy
- **Feature Engineering**: Custom sleep metrics and derived features

## 📈 Key Features

- Sleep efficiency calculation
- Activity-to-stress ratio analysis
- Digital detox recommendations
- Caffeine impact assessment
- Sleep consistency scoring
- Mood prediction based on sleep patterns

## 🎨 Customization

- Multiple theme options (Dark/Light)
- Adjustable parameters for personalized analysis
- Export functionality for data and recommendations

## 🤝 Contributing

Feel free to fork this repository and submit pull requests for improvements!

## 📄 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

- Sleep Health and Lifestyle Dataset contributors
- Streamlit community for the amazing framework
- Machine learning libraries: scikit-learn, XGBoost, Plotly

---

**Sleep better, live better! 🌙✨**
