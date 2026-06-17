# MMRag
Here's a professional README description for your **Multimodal RAG Project**:

# Multimodal RAG (Retrieval-Augmented Generation)

A Multimodal Retrieval-Augmented Generation (RAG) system that extracts, summarizes, indexes, and retrieves information from both **text and images** contained within PDF documents. The project combines document parsing, image understanding, vector search, reranking, and Large Language Models (LLMs) to generate context-aware answers.

## Features

* PDF document ingestion using Docling
* Text extraction and intelligent chunking
* Image extraction and semantic image captioning
* Automatic summarization of text and image content
* Vector embedding generation using Hugging Face embeddings
* Persistent vector storage with ChromaDB
* Hybrid retrieval with Maximum Marginal Relevance (MMR)
* Cross-Encoder reranking for improved relevance
* Context-aware question answering using LLMs
* Supports multimodal retrieval from both textual and visual content

## Architecture

1. **Document Processing**

   * Load PDF documents using Docling.
   * Extract text, images, and page content.

2. **Content Summarization**

   * Generate concise summaries for text chunks.
   * Generate semantic descriptions for extracted images.

3. **Embedding Generation**

   * Convert summaries into vector embeddings using:

     * `mixedbread-ai/mxbai-embed-large-v1`

4. **Vector Database**

   * Store embeddings in ChromaDB for efficient retrieval.

5. **Retrieval & Reranking**

   * Retrieve relevant documents using MMR search.
   * Improve ranking using:

     * `BAAI/bge-reranker-large`

6. **Question Answering**

   * Build contextual prompts from retrieved content.
   * Generate answers using an LLM.

## Tech Stack

* Python
* Docling
* ChromaDB
* LangChain
* Hugging Face Embeddings
* Sentence Transformers
* Gemini Vision (for image understanding)
* CrossEncoder Reranking
* Ollama / LLM APIs

## Use Cases

* Research paper analysis
* Enterprise document search
* Knowledge base assistants
* Technical documentation Q&A
* Multimodal information retrieval
* PDF-based intelligent chatbots

## Workflow

PDF → Text & Image Extraction → Summarization → Embeddings → ChromaDB → Retrieval → Reranking → Context Building → LLM Response

## Future Enhancements

* Support for multiple document formats
* OCR for scanned PDFs
* Metadata filtering
* Hybrid keyword + vector search
* Conversational memory
* Web-based user interface
* Multi-document knowledge base support

This project demonstrates how multimodal AI can combine textual and visual information into a unified retrieval pipeline for more accurate and context-rich question answering.
