# Multi-PDFs ChatApp AI Agent 🤖
<p align="center">
  <img src="MultiPDF_ChatApp_Flow_Infographic.png" alt="Project Architecture" width="1000">
</p>

[![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![LangChain](https://img.shields.io/badge/Langchain-⚡-blue?style=for-the-badge)](https://langchain.com/)
[![Google Gemini](https://img.shields.io/badge/Google%20Gemini-Pro-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)
[![FAISS](https://img.shields.io/badge/FAISS-Vector%20DB-orange?style=for-the-badge)](https://github.com/facebookresearch/faiss)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

An advanced RAG (Retrieval-Augmented Generation) application that lets you upload multiple PDF documents and chat with them in real-time. Powered by **LangChain**, **Google Gemini Pro**, and **FAISS Vector Database** for fast and highly accurate contextual question-answering.

---

## 🚀 Key Features

* **Multi-PDF Support:** Upload and parse multiple large PDF documents simultaneously.
* **Semantic Text Chunking:** Smart text extraction and chunking using `RecursiveCharacterTextSplitter` to maintain conversational context.
* **Google Gemini Embeddings:** Uses the state-of-the-art `models/embedding-001` for accurate text vectorization.
* **FAISS Vector Database:** Stores and indexes text embeddings locally for high-performance similarity search.
* **Conversational AI:** Engages in intelligent Q&A with context-restricted answers via the `gemini-pro` LLM.
* **Streamlit UI:** Clean, intuitive, and responsive dashboard featuring quick sidebar uploads.

---

## 🛠️ How It Works

The application operates through a streamlined pipeline:

```mermaid
graph TD
    A[Upload Multiple PDFs] --> B[Extract Raw Text - PyPDF2]
    B --> C[Text Chunking - RecursiveCharacterTextSplitter]
    C --> D[Generate Embeddings - Google Gemini API]
    D --> E[Save Local Index - FAISS Vector DB]
    F[User Query] --> G[Query Embedding]
    G --> H[Similarity Search in FAISS]
    H --> I[Retrieve Top Context Chunks]
    I --> J[Prompt Template + Chunks + Query]
    J --> K[Gemini Pro LLM Response]
    K --> L[Streamlit Output]
```

1. **PDF Text Extraction:** Read and merge all pages of the uploaded PDFs using PyPDF2.
2. **Text Chunking:** Split the combined text into overlapping blocks (default chunk size: `50,000` chars, overlap: `1,000` chars).
3. **Embedding Generation:** Vectorize the chunks using the Google Gemini embedding model.
4. **Vector Storage:** Save vectors locally to the `faiss_index` directory.
5. **Similarity Search & Retrieval:** Match user questions with relevant chunks.
6. **QA Synthesis:** Feed the matched chunks as context to the `gemini-pro` LLM to synthesize the final response.

---

## 📸 Application Screenshots

### User Interface & Sidebar Upload
![Streamlit App Interface](Multi-PDFs_ChatApp_AI-Agent-main/img/LLMApp.jpg)

### Similarity Search Retrieval
![Similarity Retrieval Flow](Multi-PDFs_ChatApp_AI-Agent-main/img/LLMframework.jpg)

### Interactive Conversational Chat
![Response Output](Multi-PDFs_ChatApp_AI-Agent-main/img/CALMOutput.jpg)

---

## 📁 Repository Directory Structure

```text
Multi-PDFs_ChatApp_AI-Agent-Main/ (Root)
│
├── README.md                                # Root README (This file)
│
└── Multi-PDFs_ChatApp_AI-Agent-main/         # Main Application Sub-Project
    ├── chatapp.py                           # Streamlit Main App entry point
    ├── requirements.txt                     # Project python dependencies
    ├── README.md                            # Inner README
    ├── .gitignore                           # Git ignore rules
    │
    ├── img/                                 # Visual Assets & Flowcharts
    │   ├── Architecture.jpg
    │   ├── Robot.jpg
    │   └── ...
    │
    └── docs/                                # Sample PDFs for immediate testing
        ├── AGI.pdf
        ├── AI Assistants.pdf
        ├── Augmented LLMs.pdf
        ├── ComputerVision.pdf
        └── Understanding LLMs.pdf
```

---

## 🔧 Installation & Setup

### Prerequisites

* Python 3.9 or higher installed.
* A Google AI Studio API key. Get yours [here](https://aistudio.google.com/).

### Steps

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/bibhukalyanbiswal/Multi-PDFs_ChatApp_AI-Agent-Main.git
   cd Multi-PDFs_ChatApp_AI-Agent-Main
   ```

2. **Install Dependencies:**
   Install requirements specified under the main folder:
   ```bash
   pip install -r Multi-PDFs_ChatApp_AI-Agent-main/requirements.txt
   ```

3. **Configure Environment Variables:**
   Create a `.env` file inside the sub-project folder (`Multi-PDFs_ChatApp_AI-Agent-main/`) or in the root:
   ```env
   GOOGLE_API_KEY=your_actual_gemini_api_key_here
   ```

---

## 🖥️ Running the Application

You can run the Streamlit app either from the root directory or by entering the project subdirectory.

**Option A (From the root directory):**
```bash
streamlit run Multi-PDFs_ChatApp_AI-Agent-main/chatapp.py
```

**Option B (From the subdirectory):**
```bash
cd Multi-PDFs_ChatApp_AI-Agent-main
streamlit run chatapp.py
```

---

## 💡 How to Use the App

1. Start the application using one of the run commands above.
2. In the sidebar under **"PDF File's Section"**, click on **"Browse files"** to upload one or multiple PDF documents.
3. Click the **"Submit & Process"** button. The app will parse, chunk, embed, and store the index.
4. Once the process is complete (`Done` is displayed), type any question regarding your PDF files in the main chat input field:
   > *"Ask a Question from the PDF Files uploaded"*
5. The Gemini Agent will extract information only from the provided PDF context and display the response.

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

## 🤝 Support & Acknowledgements

* Core application created by [@gurpreetkaurjethra](https://github.com/gurpreetkaurjethra).
* Maintained and updated by [Bibhukalyan Biswal](https://github.com/bibhukalyanbiswal).
* Special thanks to the Google Generative AI and LangChain communities.

If you find this project useful, please drop a ⭐ on [GitHub](https://github.com/bibhukalyanbiswal/Multi-PDFs_ChatApp_AI-Agent-Main)!
