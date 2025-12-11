**🧪 Drug Review Sentiment Analysis**

Sentiment Classification & Rating Prediction using NLP

This repository contains a complete end-to-end NLP project aimed at analyzing drug reviews and predicting:

1️⃣ Sentiment Class → Excellent, Average, Poor

2️⃣ User Rating Prediction → using deep learning models

The project applies classical NLP preprocessing, advanced text representations, and state-of-the-art Transformer models to interpret users’ feedback on medicines.

**🎯 Project Objective**

**Given a raw drug review, the system automatically predicts:**

✔ Sentiment polarity (3-class: Excellent / Average / Poor)

✔ User rating behavior

✔ Overall drug effectiveness trends

**This can help in:**

* Pharmacovigilance

* Drug quality monitoring

* Market feedback analysis

* Automated review understanding systems

**📊 Dataset**

**Dataset Used:** Drug Review Dataset
Contains fields such as:

*Drug / Medicine Name

* Uses

* Side Effects

* Review Text

* Rating

**🛠 Approach**

**The project includes:**

**🔹 Task 1 — Data Preprocessing**

* Remove missing values

* Remove HTML tags & URLs

* Lowercasing & tokenization

* Stopword removal

* Lemmatization

* Cleaning for ML models

* Out-of-Vocabulary (OOV) handling

* Augmentation (cropping, sentence shuffling)

**🔹 Task 2 — Text Representation**

**Multiple vectorization techniques implemented:**

**Method	Purpose**
* TF-IDF	Weighted importance of words
* Bag of Words (BoW)	Frequency-based representation
* Word2Vec	Semantic word embeddings
* FastText	Subword-aware embeddings
* GloVe	Pre-trained global word vectors

Both chunk processing and feature merging are implemented for large datasets.

**🔹 Task 3 — Deep Learning Models**

**The following models are implemented and compared:**

**🧠 Models Implemented**
**1️⃣ LSTM (Long Short-Term Memory)**

* Learns sequential patterns from reviews

* Good for long text & sentiment flow

**Outputs:**

* Sentiment class

* Continuous rating prediction

**2️⃣ BiLSTM (Bidirectional LSTM)**

* Reads text forward + backward

* Captures deeper contextual information

* Generally performs better than standard LSTM

**3️⃣ DistilBERT (Transformer Model)**

* Lightweight version of BERT

* High contextual understanding

* Fine-tuned for 3-class sentiment classification

* Achieves top accuracy among models

**📈 Evaluation Metrics**

**For all models, the following metrics are computed:**

* Accuracy

* Precision

* Recall

* F1-Score

* ROC–AUC (One-vs-Rest for 3 classes)

**Confusion Matrix**

* Per-class performance statistics

**🚀 Training Pipeline (DistilBERT)**

**Training includes:**

* Tokenization

* Train/Validation/Test splitting

* **Optimizer:** AdamW

* Learning Rate Scheduler

* GPU-optimized training

* Gradient clipping

* Model saving to disk

**Outputs:**

* Saved model directory

* Prediction logs

* Evaluation graphs

* Confusion matrices

* ROC curves

* Metrics CSV files

**🔍 Inference Pipeline**

**Supports:**

🔹 Single text prediction

🔹 Batch prediction

🔹 CSV prediction

🔹 Top-K class probability inspection

🔹 Comparison across multiple reviews

**Output includes:**

* Predicted class

* Confidence score

* Class-wise probabilities

**🌐 Gradio Web App**

* A lightweight UI is implemented allowing:

* Enter a review

* Get instant model prediction

* View probabilities

* Share public URL (Colab-compatible)

**📁 Repository Structure**
* File / Folder	Description
* preprocessing/	Cleaning and preprocessing scripts
* text_representation/	TF-IDF, BoW, and vectorization
* embeddings/	Word2Vec, FastText, GloVe embedding scripts
* models/	Trained model files (LSTM, BiLSTM, DistilBERT)
* distilbert_training/	Full training, evaluation, and testing scripts
* inference/	Scripts to run predictions
* gradio_app/	Front-end interface
* plots/	Confusion matrices, ROC curves, training graphs
* outputs/	CSVs, metrics, predictions
* README.md	Project documentation
* requirements.txt	Required Python packages
**▶️ Quick Start**
* Clone Repository
* git clone <your-repo-url>
* cd Drug_Review_Sentiment_Analysis

**Install Dependencies**
* pip install -r requirements.txt

* Run Preprocessing
* python preprocess.py

* Train DistilBERT
* python train_distilbert.py

**Run Inference**
* python inference.py --text "This medicine worked great for me!"

* Launch Gradio App
* python gradio_app.py

**LinkedIn Profile:** https://www.linkedin.com/in/muhammad-umer-154605173/
