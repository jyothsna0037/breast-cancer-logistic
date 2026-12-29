# Breast Cancer Classification using Logistic Regression

This project uses the built-in Scikit-learn Breast Cancer dataset and Logistic Regression to classify samples.

## Run locally
1. Install Python 3.10 or newer.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run:
   ```bash
   python app.py
   ```

## Deploy on Render
This is a command-line ML script, not a web app. Render Web Services require a web server that listens on a port.
To deploy this as a simple web service, the project needs a Flask/FastAPI interface. You can still push this ZIP's contents to GitHub, but it won't work as a Render Web Service in its current form.
