# Cross-Lingual Sentiment Analysis Dataset Preparation

## Datasets Used

### English Datasets
1. IMDb Movie Reviews
2. Amazon Reviews

### Hindi Datasets
1. IIT Patna Product Reviews
2. SentMix-3L

## Preprocessing Steps
- Removed duplicates
- Removed null values
- Removed URLs
- Removed special characters
- Standardized labels:
  - Positive = 1
  - Negative = 0
- Created train, validation, and test splits
- Created Hindi few-shot datasets:
  - 10 samples
  - 50 samples
  - 100 samples

## Files
- preprocessing.ipynb
- Cleaned datasets (.csv)
- Train/Validation/Test splits
- Few-shot Hindi subsets
