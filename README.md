# Wearable Activity Recognition with Leave-One-Subject-Out Transfer

## Overview
Predicts physical activities (walking, running, sitting, etc.) from wearable motion sensor data using the PAMAP2 dataset. The model is validated with leave-one-subject-out cross-validation, so it's tested on people it never trained on, as a realistic measure of how it generalises.

## Dataset
PAMAP2 Physical Activity Monitoring dataset (UCI) IMU sensors (hand, chest, ankle) + heart rate across 8 subjects.

## Approach

Loaded and cleaned ~2.8M rows of raw sensor data (removed missing values)
Segmented signals into windows of 500 samples
Feature engineering: mean and standard deviation per sensor channel per window
Random Forest classifier
Leave-One-Subject-Out cross-validation (train on 7 subjects, test on the 8th)

## Results

Mean macro F1-score: 0.836 across 8 subjects (range 0.746–0.917)


<img width="788" height="701" alt="image" src="https://github.com/user-attachments/assets/f6ea60de-46b2-42b1-bdc9-884c11e4ff26" />

## Tools
Python, Pandas, NumPy, Scikit-learn

## How to run
- Download the PAMAP2 dataset from UCI
- Place it in the `PAMAP2_Dataset/Protocol` folder
- Run `project_file.ipynb`

