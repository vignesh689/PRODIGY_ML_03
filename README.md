# PRODIGY_ML_03 – Cats vs Dogs Classification

## Project Overview
This project classifies images of cats and dogs using a Support Vector Machine (SVM) model.

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Scikit-image
- PIL

## Dataset
- Microsoft Cats and Dogs Dataset
- 1,000 cat images and 1,000 dog images used.
- Images converted to grayscale and resized to 64 × 64 pixels.

## Methodology
1. Data loading and preprocessing
2. Feature extraction using Histogram of Oriented Gradients (HOG)
3. Train-test split (80:20)
4. SVM classification using RBF kernel
5. Model evaluation

## Model Performance

| Model | Accuracy |
|---|---:|
| Linear SVM | 50.50% |
| HOG + RBF SVM | 73.75% |

## Files
- `PRODIGY_ML_03_Cats_Dogs_Classification.ipynb` – Jupyter Notebook
- `PRODIGY_ML_03_SVM_Model.pkl` – Trained SVM model
- `HOG_Settings.pkl` – HOG configuration
- `Model_Comparison_Results.csv` – Model comparison results

## Conclusion
The HOG + RBF SVM model achieved 73.75% accuracy on the test dataset, outperforming the initial Linear SVM model.

## Internship
Machine Learning Internship – Prodigy InfoTech

#ProdigyInfoTech #MachineLearning #Python #SVM
