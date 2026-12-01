 Field | Details |
|-------|---------|
| Name | Muhammad Sami |
| sapid | 70176948 |
| Sec| C|
| Course | Artificial Intelligence |
| Assignment |1st|
| Dataset | C1 https://huggingface.co/datasets/Helsinki-NLP/opus-100 (config en-ur); pretrained model
https://huggingface.co/Helsinki-NLP/opus-mt-en-ur |
| Language | Python |
| Platform | Google Colab |
How to load or download it
# ==========================================
# C1: OPUS-100 (HuggingFace)
# ==========================================
# Run this in Colab first: !pip install datasets
from datasets import load_dataset

# Load the en-ur configuration of OPUS-100
dataset = load_dataset("Helsinki-NLP/opus-100", "en-ur")

# Inspect the splits (train, validation, test)
print(dataset)
print("\nExample record:")
print(dataset['train'][0]) 
# Output format: {'translation': {'en': '...', 'ur': '...'}}
