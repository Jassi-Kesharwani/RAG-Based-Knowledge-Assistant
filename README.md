# RAG-Based Knowledge Assistant 📚

An AI-powered knowledge assistant that allows users to upload PDF documents and ask questions about their contents. It uses **Retrieval-Augmented Generation (RAG)** to retrieve relevant information from uploaded documents and generate context-aware responses.

Instead of relying only on the language model's pre-trained knowledge, the assistant uses the uploaded documents as its knowledge base to answer user queries.

## ✨ Features

- **Multiple PDF Uploads:** Upload multiple PDF documents through the Streamlit interface.
- **Document Processing:** Extracts text from PDFs and splits it into smaller, manageable chunks.
- **Semantic Search:** Generates embeddings and retrieves relevant document chunks based on user queries.
- **AI-Powered Responses:** Uses a Groq-hosted language model to generate responses using retrieved context.
- **Conversational Interface:** Provides an interactive chat interface for asking questions.
- **Conversation Memory:** Uses LangGraph's in-memory checkpointing to maintain conversational context.
- **Automatic Directory Creation:** Creates the document storage directory automatically when the application starts.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Interactive user interface |
| LangChain | Agent creation and application orchestration |
| LangGraph | Agent workflow and conversation checkpointing |
| OpenAI Embeddings | Text embedding generation |
| Groq | Large Language Model inference |
| InMemoryVectorStore | Storage and similarity search of document embeddings |
| PyPDFDirectoryLoader | Loading PDF documents |
| RecursiveCharacterTextSplitter | Splitting documents into chunks |
| python-dotenv | Environment variable management |

## ⚙️ How It Works

The application follows a Retrieval-Augmented Generation workflow:

1. **PDF Upload:** The user uploads one or more PDF documents through the Streamlit interface.
2. **Document Loading:** PyPDFDirectoryLoader extracts the text and metadata from the uploaded PDFs.
3. **Text Splitting:** RecursiveCharacterTextSplitter divides the extracted text into chunks of 1,000 characters with an overlap of 200 characters.
4. **Embedding Generation:** OpenAI's `text-embedding-3-small` model converts the document chunks into vector embeddings.
5. **Vector Storage:** The embeddings are stored in an InMemoryVectorStore.
6. **Query Processing:** The user submits a question through the chat interface.
7. **Information Retrieval:** The retrieval tool performs similarity search and retrieves the three most relevant document chunks.
8. **Response Generation:** The Groq-hosted language model uses the retrieved context to generate an answer.
9. **Conversation Management:** LangGraph's InMemorySaver maintains conversation checkpoints.

## 🏗️ Project Structure

```text
RAG-Based-Knowledge-Assistant/
│
├── rag_agent.py          # Main application
├── requirements.txt      # Python dependencies
├── .gitignore            # Files excluded from Git
├── .env                  # API keys (not committed)
│
└── docs_files/           # Uploaded PDF documents
```

The `docs_files/` directory is created automatically when the application runs. Uploaded documents and environment files are excluded from Git.

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Jassi-Kesharwani/RAG-Based-Knowledge-Assistant.git
```

### 2. Navigate to the Project Directory

```bash
cd RAG-Based-Knowledge-Assistant
```

### 3. Create a Virtual Environment

```bash
python -m venv ragvenv
```

Activate it on Windows:

```powershell
.\ragvenv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the project root directory and add your API keys:

```env
OPENAI_API_KEY=your_openai_api_key
GROQ_API_KEY=your_groq_api_key
```

Replace the placeholders with your actual API keys.

**Important:** Never upload your `.env` file or expose API keys in your source code or public repository.

### 6. Run the Application

```bash
streamlit run rag_agent.py
```

The application will open in your browser.

## 📌 Current Implementation Details

| Component | Configuration |
|---|---|
| Document Format | PDF |
| Chunk Size | 1,000 characters |
| Chunk Overlap | 200 characters |
| Embedding Model | text-embedding-3-small |
| Language Model | openai/gpt-oss-20b (Groq) |
| Retrieval Strategy | Similarity Search |
| Retrieved Chunks | Top 3 |
| Vector Database | InMemoryVectorStore |
| Conversation Checkpointing | InMemorySaver |

## 🔮 Future Improvements

- Support for additional document formats such as DOCX and TXT.
- Persistent vector database integration using ChromaDB or FAISS.
- Persistent conversation history across application restarts.
- Improved document management, including deleting and replacing uploaded documents.
- Enhanced source citations to identify the documents and pages used in generated answers.
- Better error handling and input validation.
- User authentication and personalized knowledge bases.

## ⚠️ Current Limitations

- Currently supports PDF documents only.
- Vector embeddings are stored in memory and are not persistent across application restarts.
- Conversation checkpoints are maintained in memory.
- Answers depend on the quality and content of the uploaded documents.
- OpenAI API access is required for generating embeddings, while Groq API access is required for language model inference.

## 👩‍💻 Author

**Jassi Kesharwani**

B.Tech Computer Science and Engineering

GitHub: [Jassi-Kesharwani](https://github.com/Jassi-Kesharwani)

---

⭐ If you find this project useful, consider giving it a star!