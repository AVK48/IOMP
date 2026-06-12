Chili Pepper Image Classification


Overview
This project focuses on classifying images of chili peppers into various categories using machine learning. The pipeline extracts statistical and texture-based features from images and trains multiple classifiers to accurately categorize them.

Target Categories
The models are trained to detect the following five classes:

Bari chilli

Bombai chilli

Cherry chilli

Dry chilli

Unhealthy chilli

Feature Extraction
Instead of relying solely on raw pixel values, the project extracts meaningful data from the images:

GLCM Features: Uses graycomatrix and graycoprops from skimage.feature to evaluate image textures.

Statistical Features: Uses skew and kurtosis from scipy.stats to gather distribution metrics.

Models Evaluated
Multiple models are evaluated to find the best-performing algorithm, including:

Linear Discriminant Analysis (LDA)

Support Vector Classifier (SVC)

Decision Tree Classifier

AdaBoost Classifier

LightGBM

K-Nearest Neighbors (KNN) - Tested at 75.81% accuracy

XGBoost Classifier - Selected as the final model and exported

Dependencies
Ensure you have the following libraries installed:

pandas

numpy

matplotlib & seaborn

opencv-python (cv2)

scikit-learn

lightgbm

xgboost

scikit-image

scipy

joblib

Usage and Prediction
The final trained model is an XGBoost Classifier which gets saved as xgboost_classifier.pkl inside the models/ directory.

The notebook provides a helpful predict_image function that opens a file dialog GUI, allowing users to browse their filesystem and select an image to predict its class interactively.
