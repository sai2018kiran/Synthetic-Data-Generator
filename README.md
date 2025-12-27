Synthetic Data Generator for Imbalanced Datasets
A Python implementation of SMOTE (Synthetic Minority Over-sampling Technique) and a custom clustering-based variant for handling imbalanced classification datasets.
Overview
Class imbalance is a common problem in machine learning where one class significantly outnumbers the other(s). This can lead to biased models that perform poorly on minority classes. This project provides two synthetic data generation techniques:

SMOTE: The classic algorithm that generates synthetic samples by interpolating between minority class instances
ClusterSMOTE: A novel variant that first clusters minority samples and generates synthetic data within each cluster, ensuring better distribution and reduced noise

Features

✅ Full SMOTE implementation compatible with scikit-learn
✅ Custom ClusterSMOTE with automatic cluster detection
✅ Pipeline integration for seamless workflow
✅ Comprehensive evaluation metrics and visualizations
✅ Easy-to-use API following scikit-learn conventions
