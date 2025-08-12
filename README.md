# sentiment-dashboard

# 🌐 Sentiment Analysis Dashboard

An interactive, visually intuitive web application for performing real-time sentiment analysis using Hugging Face's powerful natural language processing (NLP) models. Built with Streamlit, this dashboard delivers immediate emotional insights from text — styled with precision and deployed with security best practices in mind.

---

## 📌 Overview

This dashboard allows users to input any sentence or paragraph and receive:
- **Real-time sentiment classification** (positive, negative, neutral)
- **Confidence scores** visualized with **color-coded horizontal bars**
- A responsive, modern UI powered by **Streamlit**

Whether you're analyzing customer feedback, headlines, or social media, this app gives quick and interpretable results backed by a state-of-the-art transformer model.

---
# Example file structure
📦 sentiment-dashboard/
├── app.py
├── requirements.txt
├── .env  # ignored
└── README.md

## ⚙️ Tech Stack

- **Frontend & UI**: Streamlit
- **NLP Engine**: Transformers (via Hugging Face pipeline)
- **Language Model**: `distilbert-base-uncased-finetuned-sst-2-english`
- **Security**: Secrets handled via `.env` (locally) and Streamlit Secrets Manager (cloud)

---

## 🔐 Secret Management

This app uses an API key from Hugging Face for inference.

### ⚠️ Never hardcode your token!  
Keep it secure using:

#### 1. Local Development
Create a file named `.env` in the root of your project:

```env
HUGGINGFACE_API_KEY=your_actual_token
```

---

## 🚀 How to Clone and Run

Follow these steps to get the application running on your local machine.

**1. Clone the Repository**

```bash
git clone https://github.com/your-username/sentiment-dashboard.git
cd sentiment-dashboard
```

**2. Create a Virtual Environment**

It's recommended to use a virtual environment to keep dependencies isolated.

```bash
python -m venv venv
source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
```

**3. Install Dependencies**

Install all required packages from `requirements.txt`.

```bash
pip install -r requirements.txt
```

**4. Set Up Your API Key**

Create a `.env` file in the root directory and add your Hugging Face API key:

```env
HUGGINGFACE_API_KEY=your_hf_api_token
```

**5. Run the App**

Launch the Streamlit server.

```bash
streamlit run app.py
```

The application will open in your default web browser.