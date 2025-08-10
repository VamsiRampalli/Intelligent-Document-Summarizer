# Intelligent-Document-Summarizer
AI-powered summarization tool that condenses text from local files or web URLs using state-of-the-art NLP models. Built with Python, Hugging Face Transformers, and Newspaper3k, supporting adjustable summary lengths for quick content understanding.

# 📝 Intelligent Document Summarizer

An AI-powered summarization tool that can summarize text from **local files** or **web URLs** using Hugging Face Transformers.

## 🚀 Features
- Summarizes text from `.txt` files or URLs
- Adjustable summary length: short, medium, long
- Uses **BART-large-CNN** summarization model
- Supports most major news sites

---

## 📦 Installation
```bash
git clone https://github.com/<your-username>/intelligent-document-summarizer.git
cd intelligent-document-summarizer
python -m venv .venv
source .venv/bin/activate    # On Windows: .venv\Scripts\activate
pip install -r requirements.txt

Summarize from a file:
python main.py file data/sample_text.txt --length medium

Summarize from a URL:
python main.py url "https://www.bbc.com/news/science-environment-56837908" --length short
