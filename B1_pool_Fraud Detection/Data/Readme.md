 Field | Details |
|-------|---------|
| Name | Muhammad Sami |
| sapid | 70176948 |
| Sec| C|
| Course | Artificial Intelligence |
| Assignment |1st|
| Dataset | B1 https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction |
| Language | Python |
| Platform | Google Colab |
How to Download or load dataset
# ==========================================
# B1: Fake Job Postings (HuggingFace)
# ==========================================
# Run this in Colab first: !pip install datasets
from datasets import load_dataset
import pandas as pd

# Load the dataset directly
dataset = load_dataset("victor/real-or-fake-fake-jobposting-prediction", split="train")
df = dataset.to_pandas()

print(f"Loaded successfully! Shape: {df.shape}")
