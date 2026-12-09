<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=timeGradient&height=200&section=header&text=🧠%20docqnatool&fontSize=60&fontAlign=50" alt="docqnatool">
</p>

<p align="center">
  <a href="https://github.com/crimsonKn1ght/docqnatool/stargazers">
    <img src="https://img.shields.io/github/stars/crimsonKn1ght/docqnatool?style=for-the-badge" alt="GitHub stars">
  </a>
  <a href="https://github.com/crimsonKn1ght/docqnatool/network/members">
    <img src="https://img.shields.io/github/forks/crimsonKn1ght/docqnatool?style=for-the-badge" alt="GitHub forks">
  </a>
  <a href="https://github.com/crimsonKn1ght/docqnatool/graphs/commit-activity">
    <img src="https://img.shields.io/maintenance/yes/2025?style=for-the-badge" alt="Maintained">
  </a>
  <a href="https://github.com/crimsonKn1ght/docqnatool">
    <img src="https://img.shields.io/github/languages/top/crimsonKn1ght/docqnatool?style=for-the-badge" alt="Language">
  </a>
</p>

---

# 🧠 DocumentQNATool – AI-Powered Document Assistant

An AI-powered document question-answering application built with **Python, Streamlit, LangChain, FAISS and Groq LLM**.

Upload your documents, extract their content and ask questions using a conversational AI interface.

## 🚀 Features

- **Multiple Document Formats:** Upload PDF, DOCX and TXT files.
- **OCR Support:** Extract text from scanned documents and embedded images using Tesseract OCR.
- **AI-Powered Q&A:** Ask questions about uploaded documents using Groq-hosted LLaMA models.
- **Document Search:** Retrieve relevant document sections using TF-IDF and FAISS.
- **Chat Interface:** Interact with your documents through a conversational interface.
- **Duplicate Detection:** Identify duplicate uploads using MD5 hashing.
- **Document Statistics:** Track uploaded files, word counts and file sizes.
- **Session Management:** Clear uploaded documents and conversation history.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Frontend | Streamlit |
| LLM | Groq API (LLaMA 3.3) |
| Framework | LangChain |
| Vector Database | FAISS |
| Text Processing | TF-IDF |
| Document Processing | PyMuPDF, python-docx |
| OCR | Tesseract |
| Machine Learning | Scikit-learn, NumPy |

## 📂 Project Structure

```text
DocumentQNATool/
│
├── .devcontainer/
│   └── devcontainer.json
│
├── .gitignore
├── LICENSE
├── README.md
├── app.py
├── packages.txt
└── requirements.txt
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/aryaaaaa-prakash/DocumentQNATool.git
cd DocumentQNATool
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Install Tesseract OCR

Install Tesseract OCR on your system if you want to process scanned documents and images.

### 5. Configure the Groq API key

Get an API key from:

https://console.groq.com/

In Windows CMD, run:

```cmd
set GROQ_API_KEY=your_api_key_here
```

Replace `your_api_key_here` with your actual API key.

Keep your API key private. Never commit it to GitHub.

### 6. Run the application

```bash
streamlit run app.py
```

Open your browser at:

http://localhost:8501

## 📖 How to Use

1. Launch the application.
2. Upload one or more PDF, DOCX or TXT documents.
3. Enable OCR if your documents contain scanned images.
4. Wait for document processing and indexing.
5. Enter your questions in the chat interface.
6. Receive AI-generated answers based on retrieved document content.
7. Use the sidebar to clear documents and reset the session.

## 🔧 Configuration

The following parameters can be modified in `app.py`:

| Parameter | Default | Description |
|---|---|---|
| LLM_MODEL_NAME | llama-3.3-70b-versatile | Groq language model |
| LLM_TEMPERATURE | 0 | Response randomness |
| CHUNK_SIZE | 1000 | Document chunk size |
| CHUNK_OVERLAP | 200 | Overlap between chunks |
| SIMILARITY_TOP_K | 5 | Number of retrieved chunks |

## 🔐 Environment Variables

| Variable | Description |
|---|---|
| GROQ_API_KEY | Authentication key for Groq API |

## 📌 Future Improvements

- Support for additional document formats.
- Persistent conversation history.
- Improved retrieval and document ranking.
- Source citations with page references.
- Multi-provider LLM integration.
- Docker-based deployment.
- Automated testing and evaluation.

## 📄 License

This project is distributed under the MIT License.

See the [LICENSE](LICENSE) file for the original copyright notice and complete licensing terms.

---

**DocumentQNATool** – Making document interaction smarter with AI.

