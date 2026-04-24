# 🤖 News Classification using BERT

## 📌 Overview

This project upgrades the traditional TF-IDF approach to a **Deep Learning-based NLP model using BERT (Bidirectional Encoder Representations from Transformers)**.

The goal is to improve text understanding by capturing **context and semantic meaning**, which classical models struggle with.

---

## 📊 Dataset Overview

* Dataset: BBC News Dataset
* Total Samples: ~2225 articles
* Categories:

  * Business
  * Entertainment
  * Politics
  * Sport
  * Tech

🔗 Dataset Link: https://www.kaggle.com/datasets/yufengdev/bbc-fulltext-and-category

---

## 🚀 Why Upgrade to BERT?

### Limitations of TF-IDF:

* No understanding of context
* Treats words independently
* Struggles with ambiguous sentences

### Why BERT?

* Context-aware representations
* Understands word meaning based on surrounding words
* Handles ambiguity better

Example:

* “bank” (finance) vs “bank” (river)
  👉 TF-IDF → same
  👉 BERT → different meanings

---

## ⚙️ Approach

### 1. Minimal Preprocessing

* Used raw text (no heavy cleaning)
* Let BERT tokenizer handle text

### 2. Tokenization

* Used `bert-base-uncased`
* Converted text → tokens → input IDs
* Used attention masks

### 3. Model

* `BertForSequenceClassification`
* Pretrained weights + fine-tuning

### 4. Training

* Optimizer: AdamW
* Learning rate: 3e-5 / 5e-5
* Epochs: 1 → 3 (improved performance)

---

## 📈 Results

* Initial (1 epoch): ~90% accuracy
* After tuning (3 epochs): ~95% accuracy

### Observations:

* Strong performance in Politics & Sport
* Improved handling of ambiguous text
* Slight overprediction in some categories

---

## 🧠 Key Takeaways

* BERT understands **context, not just words**
* Requires proper tuning (epochs, learning rate)
* More powerful, but computationally expensive

---

## 🛠️ Tech Stack

* Python
* PyTorch
* HuggingFace Transformers
* Scikit-learn

---
