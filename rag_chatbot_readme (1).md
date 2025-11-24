# RAG Chatbot - Retrieval-Augmented Generation Chatbot

An intelligent chatbot powered by Retrieval-Augmented Generation (RAG) that allows users to ask questions about PDF documents. The system uses LangChain, OpenAI's GPT models, and FAISS vector storage to provide accurate, context-aware responses based on document content.

## Overview

This RAG chatbot enables natural language interaction with PDF documents by:
- Loading and processing PDF files
- Creating embeddings from document content
- Storing vectors in a FAISS database for efficient retrieval
- Using GPT-4o-mini to generate contextually relevant answers
- Implementing agentic workflows with LangGraph

## Features

- **PDF Document Processing**: Load and extract text from PDF files
- **Smart Text Chunking**: Splits documents into manageable chunks with overlap for context preservation
- **Vector Embeddings**: Creates semantic embeddings using OpenAI's embedding models
- **FAISS Vector Store**: Efficient similarity search for relevant document sections
- **LangGraph Integration**: Agentic workflow management for complex conversational flows
- **Cross-Platform Support**: Works in both Google Colab and local environments
- **GPT-4o-mini Powered**: Utilizes OpenAI's latest efficient model for responses

## Technology Stack

- **LangChain**: Framework for LLM application development
- **LangGraph**: State graph-based workflow orchestration
- **OpenAI GPT-4o-mini**: Language model for response generation
- **FAISS**: Facebook AI Similarity Search for vector storage
- **PyPDF**: PDF document loading and parsing
- **Python 3.12+**: Core programming language

## Installation

### Prerequisites
- Python 3.12 or higher
- OpenAI API key

### Install Dependencies

```bash
pip install langchain langchain-openai langchain-community langgraph python-dotenv faiss-cpu pypdf
```

## Setup

### 1. Configure API Key

Create a `.env` file in your project directory:
```
OPENAI_API_KEY=your-api-key-here
```

Or set it directly in your code:
```python
import os
os.environ["OPENAI_API_KEY"] = "your-api-key-here"
```

### 2. Prepare Your PDF Document

The chatbot can work with any PDF file. Simply have your PDF ready for upload or specify the path.

## Usage

### Running in Google Colab

1. Upload the notebook to Google Colab
2. Run the installation cell to install all dependencies
3. Set your OpenAI API key
4. Upload your PDF file when prompted
5. The system will automatically process the document and prepare it for querying

```python
# The notebook will prompt you to upload a file
from google.colab import files
uploaded = files.upload()
```

### Running Locally

1. Clone the repository:
```bash
git clone https://github.com/Kdayma00/rag-chatbot.git
cd rag-chatbot
```

2. Set up your environment:
```python
# Update the PDF path in the code
pdf_path = r"C:\path\to\your\document.pdf"
```

3. Run the notebook or convert to a Python script:
```bash
jupyter notebook rag_chatbot.ipynb
```

## How It Works

### 1. Document Loading
```python
loader = PyPDFLoader(filename)
docs = loader.load()
```
The system loads PDF documents and extracts text content page by page.

### 2. Text Chunking
```python
splitter = RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=200)
chunks = splitter.split_documents(docs)
```
Documents are split into smaller chunks (1000 characters) with 200-character overlap to maintain context.

### 3. Embedding Creation
```python
embeddings = OpenAIEmbeddings()
vectorstore = FAISS.from_documents(chunks, embeddings)
```
Text chunks are converted into vector embeddings and stored in FAISS for efficient retrieval.

### 4. Query Processing
When a user asks a question:
- The query is converted to an embedding
- FAISS finds the most relevant document chunks
- GPT-4o-mini generates a response using the retrieved context
- LangGraph manages the conversational flow

## Configuration Options

### Model Settings
```python
llm = ChatOpenAI(model_name="gpt-4o-mini", temperature=0)
```
- **model_name**: Choose your OpenAI model (gpt-4o-mini, gpt-4, etc.)
- **temperature**: Controls randomness (0 = deterministic, 1 = creative)

### Chunking Parameters
```python
chunk_size=1000      # Size of each text chunk
chunk_overlap=200    # Overlap between chunks
```

### Embedding Model
```python
embeddings = OpenAIEmbeddings()  # Uses default OpenAI embedding model
```

## Environment Detection

The code automatically detects whether it's running in Google Colab or a local environment:

```python
try:
    import google.colab
    IN_COLAB = True
except ImportError:
    IN_COLAB = False
```

This enables seamless switching between cloud and local development.

## Project Structure

```
rag-chatbot/
│
├── rag_chatbot.ipynb       # Main Jupyter notebook
├── .env                    # Environment variables (create this)
├── requirements.txt        # Python dependencies
└── README.md              # This file
```

## Key Components

### LangChain Integration
- **Document Loaders**: PyPDFLoader for PDF processing
- **Text Splitters**: RecursiveCharacterTextSplitter for intelligent chunking
- **Vector Stores**: FAISS for efficient similarity search
- **Embeddings**: OpenAIEmbeddings for semantic understanding

### LangGraph Features
- **StateGraph**: Manages conversational state
- **Tool Nodes**: Integrates retrieval tools
- **Conditional Routing**: Handles different query types

## Troubleshooting

### Common Issues

**FileNotFoundError**: Ensure your PDF path is correct
```python
# Check if file exists
import os
print(os.path.exists("your-file.pdf"))
```

**API Key Error**: Verify your OpenAI API key is set correctly
```python
print(os.environ.get("OPENAI_API_KEY"))
```

**Import Errors**: Reinstall dependencies
```bash
pip install --upgrade langchain langchain-openai
```

## Limitations

- Requires active internet connection for OpenAI API calls
- API usage incurs costs based on OpenAI's pricing
- Performance depends on PDF quality and text extraction
- Context window limited by chunk size and retrieval count

## Future Enhancements

- [ ] Support for multiple document formats (DOCX, TXT, etc.)
- [ ] Conversation memory for multi-turn dialogues
- [ ] Citation tracking for source attribution
- [ ] Local LLM support (Llama, Mistral)
- [ ] Web interface using Streamlit or Gradio
- [ ] Multi-document querying
- [ ] Advanced filtering and metadata search
- [ ] Cost tracking and optimization

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- LangChain for the comprehensive LLM framework
- OpenAI for GPT models and embeddings
- Meta AI for FAISS vector search
- The open-source community

---

**Note**: This chatbot requires an active OpenAI API key. Please ensure you have appropriate API credits and follow OpenAI's usage policies.