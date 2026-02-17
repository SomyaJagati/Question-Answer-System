# 🧠 RNN-Based Question Answering System (PyTorch)

## 📌 Overview
This project implements a simple Question-Answering (QA) system using PyTorch.

The model is trained on a custom dataset (`100_Unique_QA_Dataset.csv`) and learns to generate answers based on input questions using an RNN architecture.

This project demonstrates core NLP concepts like:
- Tokenization
- Vocabulary building
- Word-to-index mapping
- Embeddings
- Recurrent Neural Networks (RNN)

---

## 🛠️ Tech Stack
- Python
- PyTorch
- Pandas

---

## 📂 Project Workflow

1. Load dataset (Question–Answer pairs)
2. Tokenize text
3. Build vocabulary
4. Convert text to numerical indices
5. Create custom Dataset and DataLoader
6. Build RNN-based model
7. Train using CrossEntropy Loss
8. Generate predictions

---

## 🏗️ Model Architecture

- Embedding Layer (vocab_size → 50)
- RNN Layer (50 → 64 hidden units)
- Fully Connected Layer (64 → vocab_size)
- Loss: CrossEntropyLoss
- Optimizer: Adam

---

---

## 📊 Training Details
- Epochs: 20
- Learning Rate: 0.001
- Batch Size: 1

---

## 👤 Author
Somya Jagati  
B.Tech Computer Science & Engineering  
Aspiring ML Researcher

