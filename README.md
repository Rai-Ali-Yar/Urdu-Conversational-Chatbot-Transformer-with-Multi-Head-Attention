
---

## 🗣️ Urdu Conversational Chatbot — Transformer with Multi-Head Attention


---

### 📘 Overview

This project implements a **custom Urdu conversational chatbot** built **from scratch** using a **Transformer Encoder–Decoder architecture** in **PyTorch**.
The chatbot is capable of generating **fluent, context-aware Urdu responses** using **multi-head attention** for contextual representation learning.
A **Streamlit/Gradio interface** is included for **real-time Urdu conversation**.

---

### 🧠 Objectives

* Develop a **Transformer-based conversational chatbot** without using any pre-trained models.
* Implement **multi-head attention, positional encoding, and feed-forward layers** manually.
* Train and evaluate the model using standard **NLP metrics (BLEU, ROUGE-L, chrF, Perplexity)**.
* Provide an **interactive Urdu interface** for real-time chatting.
* Summarize results and findings in a **Medium blog post**.

---

### 📂 Dataset

**Dataset Used:** [Urdu Dataset (20,000 Sentences)](https://www.kaggle.com/datasets/muhammadahmedansari/urdu-dataset-20000)

* Contains Urdu conversational pairs for chatbot training.
* Data preprocessing includes:

  * Normalization (removing diacritics, standardizing Alef & Yeh)
  * Tokenization
  * Vocabulary creation
  * Train/Validation/Test split (80%/10%/10%)

---

### ⚙️ Model Architecture

The model follows the **original Transformer architecture** with:

* **Encoder:** Captures global context using multi-head self-attention
* **Decoder:** Generates Urdu text token-by-token using encoder outputs
* **Key Components:**

  * Multi-Head Attention
  * Positional Encoding
  * Layer Normalization
  * Feed-Forward Network
  * Residual Connections

**Hyperparameters:**

| Parameter      | Value              |
| -------------- | ------------------ |
| Embedding Dim  | 256 / 512          |
| Heads          | 2                  |
| Encoder Layers | 2                  |
| Decoder Layers | 2                  |
| Dropout        | 0.1 – 0.3          |
| Batch Size     | 32 / 64            |
| Learning Rate  | 1e-4 – 5e-4 (Adam) |

**Training Strategy:**

* Teacher Forcing
* Validation based on BLEU score
* Best model saved automatically

---

### 📊 Evaluation

**Automatic Metrics:**

* BLEU
* ROUGE-L
* chrF
* Perplexity

**Human Evaluation:**
Rated on a 1–5 scale for:

* Fluency
* Relevance
* Adequacy

**Qualitative Results:**
Model responses are compared against human references to analyze Urdu language understanding and generation quality.

---

### 💬 Inference & UI

Developed using **Streamlit** / **Gradio** for interactive testing.
**Features:**

* Urdu input box (Right-to-Left support)
* Chat history display
* Model response generation
* Choice between **Greedy** or **Beam Search** decoding

**Run Locally:**

```bash
# Install dependencies
pip install -r requirements.txt

# Run Streamlit app
streamlit run app.py

# OR run Gradio interface
python gradio_app.py
```

---

### 🚀 Deployment

* Deployed via **Streamlit Cloud** or **Gradio public link**.
* Supports **real-time Urdu chatting** with correct text rendering.

---

### 👥 Contributors

| Name             | Role                                  |
| ---------------  | ------------------------------------- |
| Ali Yar          | Model Implementation & UI Integration |
| Waleed Ahmed     | Data Preprocessing & Evaluation       |

---


### 🏆 Key Highlights

✅ Transformer implemented completely from scratch (no pre-trained models)
✅ End-to-end Urdu chatbot pipeline (data → training → inference → deployment)
✅ Supports real-time interaction with contextual Urdu responses
✅ Strong performance on BLEU, ROUGE-L, and human evaluation

---

### 🛠️ Tech Stack

* **Language:** Python
* **Framework:** PyTorch
* **Interface:** Streamlit / Gradio
* **Libraries:** NumPy, TorchText, NLTK, SacreBLEU, Matplotlib

---


### 📜 License

This project is for **academic purposes** and follows the guidelines of the course assignment.

---

