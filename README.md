# Building Android Application for Diabetes Prediction ML Model - MIT App Inventor

A complete machine learning project that demonstrates how to build an Android application for diabetes prediction using MIT App Inventor and a trained ML model deployed as an API.

## 📋 Project Overview

This project combines machine learning with mobile development to create a practical diabetes prediction application. The workflow includes:

1. **Machine Learning Model**: Training a diabetes prediction model using scikit-learn
2. **API Development**: Creating a Flask API to serve the ML model via Ngrok
3. **Mobile App**: Building an Android app using MIT App Inventor that communicates with the API

## 📁 Project Structure

```
.
├── Diabetes prediction - Model training.ipynb    # ML model training notebook
├── api_for_android_app.ipynb                      # Flask API setup notebook
├── diabetes_prediction_app.aia                    # MIT App Inventor project file
├── diabetes.csv                                   # Dataset for training
├── diabetes_model.pkl                             # Trained model (pickle file)
└── README.md                                      # Project documentation
```

## 🛠️ Technologies Used

- **Python**: ML model training (scikit-learn, pandas, numpy)
- **Flask**: REST API for serving predictions
- **Ngrok**: Expose local Flask API to the internet
- **MIT App Inventor**: Android app development
- **Jupyter Notebook**: Data analysis and API testing

## 📝 Files Description

### 1. Diabetes prediction - Model training.ipynb
- Loads and explores the diabetes dataset
- Trains a machine learning model for diabetes prediction
- Evaluates model performance
- Saves the trained model as `diabetes_model.pkl`

### 2. api_for_android_app.ipynb
- Creates a Flask API server
- Loads the trained model
- Provides endpoints for diabetes prediction
- Sets up Ngrok tunneling for remote access

### 3. diabetes_prediction_app.aia
- MIT App Inventor project file
- Contains the UI and logic for the Android application
- Communicates with the API to get predictions
- Import this file in MIT App Inventor to view/modify the app

### 4. diabetes.csv
- Dataset containing diabetes-related medical attributes
- Used for training and testing the ML model

## 🚀 How to Use

### Step 1: Train the Model
1. Open `Diabetes prediction - Model training.ipynb` in Jupyter Notebook
2. Run all cells to train the model
3. The trained model will be saved as `diabetes_model.pkl`

### Step 2: Set Up the API
1. Open `api_for_android_app.ipynb` in Jupyter Notebook
2. Install required packages: `flask`, `ngrok`
3. Run all cells to start the API
4. Copy the Ngrok URL provided (this will be used in the Android app)

### Step 3: Build/Run the Android App
1. Go to [MIT App Inventor](http://appinventor.mit.edu/)
2. Create a new project or import `diabetes_prediction_app.aia`
3. Update the API endpoint URL with your Ngrok URL
4. Build and test the app on an Android device

## 📊 Model Performance

The diabetes prediction model achieves reliable accuracy on the test dataset. Refer to the training notebook for detailed performance metrics.

## 📱 Features

- ✅ Real-time diabetes prediction
- ✅ User-friendly Android interface
- ✅ Secure API communication
- ✅ Instant results display

## 🔌 API Endpoints

The Flask API provides the following endpoint:

```
POST /predict
Content-Type: application/json

Body: {
    "pregnancies": float,
    "glucose": float,
    "blood_pressure": float,
    "skin_thickness": float,
    "insulin": float,
    "bmi": float,
    "diabetes_pedigree": float,
    "age": float
}

Response: {
    "prediction": 0 or 1  (0: No Diabetes, 1: Diabetes)
}
```

## 🛠️ Requirements

- Python 3.7+
- scikit-learn
- Flask
- pandas
- numpy
- ngrok

Install dependencies:
```bash
pip install scikit-learn flask pandas numpy ngrok
```

## 📝 Notes

- The model uses Ngrok to expose the local Flask API publicly
- The Ngrok URL is temporary and changes each time you restart the API
- Update the Android app with the new Ngrok URL whenever you restart the API

## 👤 Author

**Zaime Zaman**

## 📄 License

This project is open source and available for educational purposes.

## 🤝 Contributing

Feel free to fork this repository and submit pull requests for any improvements!
