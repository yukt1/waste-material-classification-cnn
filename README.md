\# Waste Material Classification — CNN (7-Class Image Classifier)



Built a Convolutional Neural Network (CNN) to classify waste images into \*\*7 categories\*\* for automated waste segregation / smart recycling applications.



---



\## Dataset Summary (Key Metrics)

\- \*\*Total images:\*\* 7,625

\- \*\*Classes (7):\*\* Cardboard, Food\_Waste, Glass, Metal, Other, Paper, Plastic

\- \*\*Image size used:\*\* 224 × 224 × 3

\- \*\*Train / Validation split:\*\* 80% / 20%

&nbsp; - \*\*Train shape:\*\* (6,100, 224, 224, 3)

&nbsp; - \*\*Validation shape:\*\* (1,525, 224, 224, 3)



\### Class Imbalance (Images per class)

\- Cardboard: 540  

\- Food\_Waste: 1,000  

\- Glass: 750  

\- Metal: 1,000  

\- Other: 1,010  

\- Paper: 1,030  

\- Plastic: 2,295  



---



\## Modeling Approach

\### 1) Baseline CNN

\- Built a baseline CNN using stacked \*\*Conv2D + MaxPooling\*\* blocks followed by dense layers.

\- Normalized pixel values (rescaling) before training.



\*\*Baseline validation accuracy:\*\* ~22.6%



\### 2) Improved CNN with Data Augmentation

To reduce overfitting and improve generalization, added augmentation:

\- Random flips

\- Random rotations

\- Random zoom/translations (as used in the notebook)



\*\*Best validation accuracy achieved:\*\* \*\*~40.13%\*\*  

\*\*Best validation loss:\*\* \*\*~1.713\*\*



---



\## Results \& Interpretation

\- Performance is \*\*moderate\*\* due to:

&nbsp; - \*\*High inter-class similarity\*\* (e.g., plastic vs other, paper vs cardboard)

&nbsp; - \*\*Class imbalance\*\* (Plastic has ~4.2× more samples than Cardboard)

\- Augmentation improved generalization and increased validation accuracy from ~22.6% → \*\*~40.1%\*\*.



---



\## Tech Stack

\- Python

\- Jupyter Notebook

\- TensorFlow / Keras

\- NumPy, Pandas

\- Matplotlib (visualizations)

\- scikit-learn (metrics/utilities)



---



\## Project Structure

waste-material-classification-cnn/

├─ data/ # (optional) keep dataset here locally (not pushed)

├─ notebooks/

│ └─ CNN\_Waste\_Segregation.ipynb

├─ README.md

├─ requirements.txt

└─ .gitignore



Future Improvements



Use transfer learning (MobileNetV2 / ResNet50 / EfficientNet) to improve accuracy significantly.



Add class weights or oversampling to reduce imbalance impact.



Add confusion matrix + per-class precision/recall for clearer error analysis.



Package as a small Streamlit demo (upload image → predicted class).

