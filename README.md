# 📰 Clickbait Headline Classification

A machine-learning notebook that classifies news headlines as **clickbait** or **non-clickbait**, combining text features with punctuation-pattern analysis.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

## About

Clickbait headlines use sensational wording and punctuation to attract clicks. This project explores how well those signals can be detected automatically: it engineers features from headline punctuation (commas, brackets, exclamation and question marks, and more), visualizes how they relate to the clickbait label, and trains a classifier to distinguish clickbait from regular headlines.

Developed as part of my Artificial Intelligence coursework at UIN Ar-Raniry Banda Aceh.

## Approach

1. **Data loading & exploration** — headline dataset (`all_agree.csv`) with clickbait labels
2. **Feature engineering** — counts of punctuation marks in each headline (commas, parentheses, exclamation marks, question marks, semicolons, etc.)
3. **Visualization** — box plots comparing punctuation patterns between clickbait and non-clickbait headlines
4. **Modeling** — train/test split and classification with scikit-learn / TensorFlow

## Tech Stack

- Python
- TensorFlow
- scikit-learn
- pandas · NumPy
- Matplotlib · Seaborn

## How to Run

```bash
git clone https://github.com/musyarraf/clickbait-headline-classification.git
cd clickbait-headline-classification
jupyter notebook kecerdasan_buatan_1.ipynb
```

> The notebook expects the headline dataset (`all_agree.csv`) in the working directory.

## Author

**M. Fais Musyarraf** — Information Technology, UIN Ar-Raniry Banda Aceh
