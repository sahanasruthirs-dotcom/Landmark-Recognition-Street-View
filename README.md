# Google Street View: Landmark Recognition

A deep learning image classification project that predicts the landmark shown in an uploaded image.

## Overview
The project prepares a labeled landmark image dataset, trains a TensorFlow/Keras image classifier, and predicts the landmark category for new images. The trained model is saved as `landmark_model.keras` so it can be reused without retraining.

## Technologies Used
- Python
- TensorFlow and Keras: model building and training
- NumPy and Pillow: image processing
- Matplotlib: training curves and visualization
- Google Colab

## Implementation Details
1. **Dataset preparation:** download and organize landmark images by category.
2. **Preprocessing:** resize images and prepare them for model input.
3. **Splitting:** separate training and validation sets.
4. **Model:** build and train an image classification model in Keras.
5. **Prediction:** upload a new image and predict its landmark class.
6. **Evaluation:** review training and validation accuracy.
7. **Saving:** export the trained model to `landmark_model.keras`.

## Results
The model outputs class probabilities and selects the landmark with the highest probability. Training and validation accuracy curves are plotted in the notebook.

Add screenshots to an `images/` folder:
```
![Sample prediction](images/sample_prediction.png)
```

## Project Structure
```
Landmark-Recognition-Street-View/
├── google_landmark.ipynb    # Data preparation, training, prediction
├── landmark_model.keras     # Saved trained model
├── requirements.txt
└── README.md
```

## Setup Instructions
```bash
git clone https://github.com/sahanasruthirs-dotcom/Landmark-Recognition-Street-View.git
cd Landmark-Recognition-Street-View
pip install -r requirements.txt
```

## Usage
**Train or explore:** open `google_landmark.ipynb` in Google Colab and run the cells in order.

**Predict with the saved model:**
```python
from tensorflow import keras
model = keras.models.load_model("landmark_model.keras")
```
Load an image, resize it to the model's input size, and call `model.predict(...)`.

## Limitations
- The model recognizes only the landmark classes it was trained on.
- Unusual angles, poor lighting or obstructions can cause wrong predictions.
- Predictions on a few images do not establish overall accuracy.

## Future Improvements
- Add more landmark classes and data augmentation
- Evaluate on a separate labeled test set
- Show top-3 predictions with confidence scores
- Build a web interface or API for uploads

## Author
**Sahana Sruthi R.S.** · B.Tech CSE (AI & Data Analytics)
[LinkedIn](https://www.linkedin.com/in/sahana-sruthi-r-s-4612b4315) · [Portfolio](https://sahanasruthirs-dotcom.github.io)
