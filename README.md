
# 📚 LearnAssist – AI-Powered Personalized Learning Assistant

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-Framework-red)
![Gemini](https://img.shields.io/badge/Google-Gemini-purple)
![LangChain](https://img.shields.io/badge/LangChain-AI-green)
![FAISS](https://img.shields.io/badge/FAISS-Vector_Search-orange)

## 📖 Overview

LearnAssist is an AI-powered personalized learning assistant designed to make studying smarter, easier, and more interactive.

The application allows users to upload PDF documents and interact with their study materials using Generative AI and Retrieval-Augmented Generation (RAG).

By leveraging Google Gemini, LangChain, and FAISS, LearnAssist helps students understand complex topics, generate summaries, create flashcards, and receive context-aware answers from their documents.

## 🎯 Project Objectives

- Simplify complex educational content using AI.
- Improve learning efficiency and knowledge retention.
- Provide intelligent document-based question answering.
- Support personalized and multilingual learning.
- Reduce the time required for manual studying and revision.

## ✨ Key Features

- 📄 **PDF Processing:** Upload and analyze multiple PDF documents.
- 🤖 **AI Question Answering:** Ask questions and receive context-aware answers.
- 📝 **Smart Summarization:** Generate concise summaries of lengthy documents.
- 🧠 **Flashcard Generation:** Create interactive study materials for revision.
- 🌐 **Multilingual Translation:** Translate educational content into different languages.
- 🔍 **Key Concept Extraction:** Identify important topics and concepts.
- 📊 **Text Complexity Analysis:** Analyze document readability.
- 🔐 **User Authentication:** Manage user accounts and profiles.
- 📜 **Chat History:** Save and revisit previous learning conversations.
- 📧 **Document Sharing:** Share processed documents through email.
- 🧩 **Quiz Generation:** Automatically generate quizzes (under improvement).
- 🔊 **Audio Learning:** Text-to-speech functionality (planned feature).

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python 3.11 |
| User Interface | Streamlit |
| Generative AI | Google Gemini Pro |
| AI Framework | LangChain |
| Vector Database | FAISS |
| Document Processing | PyPDF2 |
| NLP | Transformers, Sentence Transformers |
| Database | SQLite |
| Machine Learning | Scikit-learn |
| Visualization | Matplotlib, Seaborn |
| Translation | Deep Translator |
| Audio | Google Text-to-Speech |
| Environment Management | Python-dotenv |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[User] --> B[Streamlit Interface]
    B --> C[PDF Upload]
    C --> D[Text Extraction]
    D --> E[Text Chunking]
    E --> F[Vector Embeddings]
    F --> G[FAISS Vector Database]
    B --> H[User Question]
    H --> I[LangChain Retrieval]
    G --> I
    I --> J[Google Gemini LLM]
    J --> K[Context-Aware Response]
    K --> B
```

## ⚙️ How It Works

1. The user uploads one or more PDF documents.
2. The application extracts text from the uploaded files.
3. The extracted text is divided into smaller chunks.
4. Vector embeddings are generated and stored in FAISS.
5. Relevant document content is retrieved using semantic search.
6. Google Gemini processes the retrieved information.
7. The application generates context-aware responses and learning materials.

## 📁 Project Structure

```text
LearnAssist/
│
├── src/
│   ├── auth/
│   ├── config/
│   ├── services/
│   ├── ui/
│   ├── utils/
│   └── main.py
│
├── requirements.txt
├── .gitignore
└── README.md
```

## 🚀 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/RAFI2828/LearnAssist.git
cd LearnAssist
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

For Windows:

```bash
venv\Scripts\activate
```

For Linux or macOS:

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root directory.

```env
GOOGLE_API_KEY=your_google_api_key
```

For optional email sharing functionality:

```env
EMAIL_ADDRESS=your_email_address
EMAIL_APP_PASSWORD=your_email_app_password
```

Get your Gemini API key from:

https://aistudio.google.com/apikey

### 5. Run the application

```bash
streamlit run src/main.py
```

Open the application in your browser:

```text
http://localhost:8501
```

## 💡 Use Cases

- College students preparing for examinations.
- Researchers analyzing academic documents.
- Teachers preparing educational materials.
- Professionals studying technical documentation.
- Individuals learning new subjects independently.

## 🔒 Security

- API keys are managed using environment variables.
- Sensitive credentials should never be committed to GitHub.
- Only trusted FAISS indexes should be loaded.
- Local user databases should not be uploaded publicly.

## 🔮 Future Enhancements

- Cloud-based deployment.
- Improved AI quiz generation.
- Voice-based learning assistant.
- AI-generated mind maps.
- Personalized learning recommendations.
- Advanced learning analytics.
- Support for additional document formats.
- Mobile application integration.

## 🤝 Contributing

Contributions, suggestions, and bug reports are welcome.

Feel free to fork the repository, open an issue, or submit a pull request.

## 👤 Repository Maintainer

**Shaik Mohammad Rafi**

- GitHub: https://github.com/RAFI2828
- LinkedIn: https://www.linkedin.com/in/rafi-shaik-a86b22451/

## 🙏 Acknowledgements

- Google Gemini
- LangChain
- Streamlit
- FAISS
- Original project: https://github.com/anubhab-m02/PDF-QnA

---

⭐ If you find this project useful, consider giving the repository a star!
