# 📰 BBC News Headline Categorization with RNNs

## 📌 Situation
BBC needed a way to **auto‑categorize thousands of daily news headlines** into relevant categories to improve recommendations.

## 🎯 Task
Design a deep learning pipeline that captures **temporal context in text** — something traditional classifiers couldn’t handle.

## ⚙️ Action
- Preprocessed **2,225 articles** (lemmatization, stop word removal, tokenization).
- Built a **Simple RNN classifier** with embeddings + recurrent layers.
- Implemented **gradient clipping** and **early stopping** to stabilize training.
- Explored alternatives like **LSTMs** and **GRUs** for stronger temporal modeling.

## 📈 Result
- Achieved **~62% accuracy** with vanilla RNNs.
- Identified that **LSTMs/GRUs outperform RNNs** on longer sequences.
- Opened the door to **Transformer‑based models (BERT)** for future improvements.

## 💡 Key Insight
RNNs are a great starting point, but **LSTMs, GRUs, and Transformers are the real game‑changers** for text classification.  
This project highlights the **evolution from sequential modeling to attention‑based architectures** in NLP.
