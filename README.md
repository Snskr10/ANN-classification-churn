# ANN Classification - Customer Churn

This project trains an Artificial Neural Network (ANN) to predict customer churn
and provides a Streamlit app for interactive predictions.

## Project Structure

- `experiments.ipynb` - data prep, training, and model artifacts
- `prediction.ipynb` - example inference workflow
- `app.py` - Streamlit app for churn prediction
- `model.h5` - trained model
- `label_encoder_gender.pkl`, `onehot_encoder_geo.pkl`, `scaler.pkl` - preprocessors
- `requirements.txt` - dependencies

## Setup

```bash
pip install -r requirements.txt
```

## Train

Open and run `experiments.ipynb`. This will:
- preprocess the dataset
- train the ANN
- save the model and preprocessing artifacts

Note: the dataset folder is ignored in git. Place `Churn_Modelling.csv` under
`Dataset/` if you want to retrain.

## Predict (Notebook)

Run `prediction.ipynb` after the model and preprocessors are created.

## Run the App

```bash
streamlit run app.py
```

## Notes

- The model and preprocessing artifacts are required for the app to run.
- If you retrain, make sure to overwrite the `.pkl` files and `model.h5`.
