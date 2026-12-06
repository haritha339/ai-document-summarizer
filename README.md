# 📚 AI Document Summarizer

An AI-powered application that summarizes text, PDF documents, Word documents, and images using Google's Gemini API.

## ✨ Features

- Summarize text entered by users.
- Upload PDF, DOCX, and TXT files.
- Analyze PNG and JPG images.
- Choose different summary styles and languages.
- Download generated summaries.
- Elegant cream-and-beige user interface.

## 🛠️ Technologies Used

- Python
- Streamlit
- Google Gemini API
- PyPDF
- python-docx
- Pillow
- python-dotenv

## 🚀 Installation and Setup

1. Clone this repository.
2. Create and activate a Python virtual environment.
3. Install dependencies:

   `pip install -r requirements.txt`

4. Create a `.env` file in the project folder and add your Gemini API key:

   `GEMINI_API_KEY=your_api_key_here`

5. Start the application:

   `streamlit run app.py`

## 🔐 Security

Never upload your `.env` file or API key to GitHub.

## 🔮 Future Enhancements

- Retrieval-Augmented Generation (RAG)
- Semantic search and embeddings
- Source-grounded question answering
- Summary quality evaluation
