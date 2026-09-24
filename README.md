# Kaplan-Meier (KM) Encoding
Code implementation for the 'Kaplan-Meier Encoder of Categorical Features for Survival Analysis' paper by Iris-Ioana Roatis, Niall Adams and Edward AK Cohen

R scripts:
- synthetic_exp.R: Compares KM encoding with OH on simulated survival data, allowing control over sample size, categorical cardinality, censoring, and the true category effects. Generates Fig 2,3,4,5.
- real_datasets.R: Applies the same KM encoding and OH comparison to real-world survival datasets using repeated train/test splits, supporting multiple categorical variables and dataset-specific preprocessing. Generates Fig 6,7,8,9.
