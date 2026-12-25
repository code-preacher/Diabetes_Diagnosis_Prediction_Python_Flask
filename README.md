# Diabetes Prediction in Women (Flask)

Predicts diabetes from ten symptoms such as thirst, weight loss, blurry vision and slow healing.

## Features

- Web form for the ten factors
- Decision tree classifier (scikit-learn) trained on `factors.csv`
- `app3.py` is an alternative version of the app

## Built with

- Python
- Flask
- scikit-learn
- pandas
- Bootstrap
- jQuery

## Getting started

1. Install Python 3.
2. Clone the repository and install the packages:

   ```bash
   git clone https://github.com/code-preacher/Diabetes_Diagnosis_Prediction_Python_Flask.git
   cd Diabetes_Diagnosis_Prediction_Python_Flask
   pip install -r requirements.txt
   ```
3. Extract this archive into the folder that contains it. It holds the CSS, JavaScript, image or other asset files: `extract_static_folder.zip`.
4. Run it:

   ```bash
   python app.py
   ```
5. Open `http://localhost:5000`.

## Notes

- The model is retrained on every request, so the same answers can give different results.
- This is an educational project. It is not medical advice and must not replace a health professional.
