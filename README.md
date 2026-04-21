Fake News Detection System using CNN-BiLSTM with Attention
Overview

This project focuses on detecting whether a news article is fake or real using a hybrid deep learning approach.

With the rapid spread of misinformation online, it becomes important to automatically identify misleading content. 
This system combines multiple deep learning techniques along with simple feature engineering to improve accuracy and reliability.

Objective
Build a model to classify news as Fake (0) or Real (1)
Capture both text patterns and context
Improve detection using attention mechanism + handcrafted features
Model Architecture

The system uses a hybrid architecture:

Embedding Layer → Converts words into vectors
CNN → Extracts important phrases/patterns
BiLSTM → Understands context from both directions
Multi-Head Attention → Focuses on important words
Feature Fusion → Combines deep features + manual features
Dense + Sigmoid → Final classification

 Methodology
1. Dataset
Two files: Fake.csv and True.csv
Total samples: 44,898
Labels:
Fake → 0
Real → 1
2. Preprocessing
Remove special characters
Convert to lowercase
Remove stopwords
3. Feature Engineering

Extra features used:

Capitalization Ratio
Sentiment Polarity
Subjectivity

These help detect writing style differences.

4. Tokenization
Vocabulary size: 10,000
Sequence length: 200
5. Training Setup
Optimizer: Adam
Epochs: 5
Batch size: 64
Dropout: 0.3
Results
Accuracy: ~98.94%
Precision / Recall / F1: ~0.99

Model shows:

High accuracy
Low overfitting
Stable training

 Key Features

✔ Hybrid deep learning model
✔ Attention mechanism for better focus
✔ Combines deep + manual features
✔ High accuracy with low complexity
✔ Works well for real-world applications

 Project Structure
project/
│
├── dataset/
│   ├── Fake.csv
│   ├── True.csv
│
├── sample_data/
│   ├── fake_sample.csv
│   ├── true_sample.csv
│
├── model/
│   ├── model.py
│
├── preprocessing/
│   ├── preprocess.py
│
├── README.md

How to Run
1. Install dependencies
pip install numpy pandas tensorflow sklearn
2. Run model
python model.py

Example Workflow
Load dataset
Preprocess text
Extract features
Tokenize
Train model
Predict output

Applications
Social media monitoring
News verification systems
Fact-checking platforms
Content moderation

Limitations
Only uses text data (no images/videos)
Limited handcrafted features
Needs more diverse datasets

Future Scope
Use transformer models like BERT
Add multimodal data (images/videos)
Real-time deployment
Improve explainability

Authors
Abhisek Kushwah
Amartya Majumder
Adithya Anand
Ankit Singh Kushwah

Final Note

This project shows how combining multiple techniques (CNN + LSTM + Attention + Features) can significantly improve fake news detection performance while keeping the model efficient.
