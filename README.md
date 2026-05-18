# Pizza Restaurant RAG Chatbot 🍕

A Retrieval-Augmented Generation (RAG) chatbot built using:

- LangChain
- Google Gemini API
- Ollama Embeddings
- Chroma Vector Database
- Restaurant Reviews Dataset

The chatbot retrieves relevant restaurant reviews from a vector database and uses Gemini to generate intelligent answers to user questions.

---

# Features

- Uses RAG (Retrieval-Augmented Generation)
- Stores embeddings in ChromaDB
- Uses `mxbai-embed-large` embedding model from Ollama
- Uses `Gemini 2.5 Flash` for response generation
- Streams responses in real-time
- Semantic search over restaurant reviews
- Environment variable support using `.env`

---

# Project Structure

```bash
project/
│
├── main.py                         # Main chatbot application
├── vector.py                       # Vector database creation & retriever
├── realistic_restaurant_reviews.csv
├── requirements.txt
├── .env
└── chrome_langchain_db/            # Chroma vector database
```
# Technologies Used

- Python
- LangChain
- Google Gemini API
- Ollama
- ChromaDB
- Pandas

# Installation
**1. Clone the Repository**
```bash
git clone https://github.com/your-username/pizza-rag-chatbot.git
cd pizza-rag-chatbot
```

**2. Create Virtual Environment**

Windows
```bash
python -m venv venv
venv\Scripts\activate
```
Mac/Linux
```bash
python3 -m venv venv
source venv/bin/activate
```
**3. Install Dependencies**
```bash
pip install -r requirements.txt
```
## Install Ollama

<b>Download and install Ollama:</b>

- macOS/Linux/Windows:

Ollama Official Website

## Pull Embedding Model

Run the following command:
```bash
ollama pull mxbai-embed-large
```
## Setup Environment Variables

Create a .env file in the root directory:
```bash
GOOGLE_API_KEY=your_google_api_key_here
```
- <b>Get your Gemini API key from : Google AI Studio</b>

# Dataset Format

| Title       | Review           | Rating | Date       |
| ----------- | ---------------- | ------ | ---------- |
| Great Pizza | Amazing taste... | 5      | 2025-01-01 |

# How It Works
### Step 1 — Create Embeddings

Restaurant reviews are converted into vector embeddings using:

```python 
OllamaEmbeddings(model="mxbai-embed-large")
```
### Step 2 — Store in ChromaDB

The embeddings are stored locally using Chroma:

```python
Chroma(
    collection_name="restaurant_reviews",
    persist_directory="./chrome_langchain_db"
)
```
### Step 3 — Retrieve Relevant Reviews

When a user asks a question:

```python
reviews = retriever.invoke(question)
```

LangChain retrieves the top matching reviews using semantic similarity search.

### Step 4 — Generate Response with Gemini

**Gemini receives:**
- User question
- Retrieved reviews

and generates a contextual answer.

## Run the Project
```python
python main.py
```

## Important Notes
- Make sure Ollama is running locally.
- The vector database is automatically created on first run.
- Delete chrome_langchain_db/ if you want to rebuild embeddings.
- Do not upload your .env file to GitHub.

## Future Improvements
- Add FastAPI backend
- Create React frontend
- Add conversation memory
- Deploy using Docker
- Support multiple restaurants
- Add filtering by rating/date

## Troubleshooting
```bash 
Ollama Not Found
```

- Make sure Ollama is installed and running:

```bash 
ollama serve
```
## API Key Error

If you see:

```GOOGLE_API_KEY is missing```

- Check your .env file.

## License

This project is open-source and available under the MIT License.

## Author

Built with ❤️ using LangChain and Gemini.
