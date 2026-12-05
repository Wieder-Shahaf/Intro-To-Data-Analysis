# Student Academic Performance

An exploratory analysis of more than 30,000 student records, followed by a classification experiment. The question is whether reported study habits, test preparation, and background variables help identify students whose average exam score exceeds 79.

[Analysis notebook with saved plots](Exploratory_Analysis_of_Student_Academic_Performance.ipynb) · [Written report (PDF)](Exploratory%20Analysis%20of%20Student%20Academic%20Performance.pdf)

## What the accuracy hides

Cross-validation selected **22 neighbors**. On the saved test split, accuracy was **77.1%**. Of the 1,416 students in the higher-scoring group, the classifier identified **236** and missed **1,180**, yielding **16.7% recall**. Predicting the larger class for everyone would already reach **76.9% accuracy** on this split.

| Actual group | Predicted lower | Predicted higher |
|---|---:|---:|
| Lower or equal to 79 | 4,489 | 224 |
| Higher than 79 | 1,180 | 236 |

The notebook explores score distributions and associations before fitting the classifier. The target comes from the mean of math, reading, and writing scores, and the three raw scores are excluded from the model inputs.

**Reproduce the analysis.** Download `Expanded_data_with_more_features.csv`, place it beside the notebook, and run in Jupyter with pandas, NumPy, seaborn, Matplotlib, and scikit-learn. The notebook shuffles rows before splitting, so reruns can vary. [Dataset on Kaggle](https://www.kaggle.com/datasets/desalegngeb/students-exam-scores)
