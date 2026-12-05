# Explainable Phishing Detection

A COMP4802 team project that classifies websites as phishing or legitimate
using extracted website features. We compared logistic regression, a
decision tree, and a random forest, then examined what drove their predictions.

## Results

- Reduced 87 input features to 10 using variance filtering and mutual information.
- The tuned random forest achieved 94.0% accuracy and an F1 score of 0.940
  on 2,286 held-out records.
- SHAP and permutation feature importance agreed on the four most influential
  features. We also used SHAP to explain individual predictions.

## Project files

- [Jupyter notebook with saved results](phishing_detection.ipynb)
- [Technical report](technical_report.pdf)

The notebook can be read directly on GitHub. To rerun the main analysis,
place `dataset_phishing.csv` beside the notebook. The external validation
sections use separate datasets described in the report.

https://www.kaggle.com/datasets/shashwatwork/web-page-phishing-detection-dataset

I trained and tuned the random forest, evaluated it against our baseline classifiers, 
and analyzed model behavior using regression coefficients, decision tree rules, and SHAP. 
I also compared the SHAP findings with the team’s permutation feature importance results 
and contributed to the technical report.
