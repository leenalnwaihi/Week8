# Week 8 - Retrieval-Augmented Generation (RAG)

## Overview
This week focuses on building a Retrieval-Augmented Generation
(RAG) pipeline using a news articles dataset.

The first two days focus on document preparation, chunking,
embedding generation, and vector storage using ChromaDB.

## Day 1 - Document Preparation

- Explored the main stages of the RAG pipeline.
- Loaded the news articles dataset.
- Removed duplicate records.
- Assigned a unique ID to each document.
- Prepared the documents for indexing.

### Results

| Description | Count |
|-------------|-------|
| Original Documents | 2,225 |
| Duplicate Records | 98 |
| Cleaned Documents | 2,127 |

## Day 2 - Chunking, Embedding and Indexing

- Applied token-based chunking with overlap to preserve context.
- Generated unique chunk IDs and associated metadata.
- Generated semantic embeddings using MiniLM-L6.
- Applied batch processing to reduce memory usage.
- Stored documents, embeddings, and metadata in ChromaDB.
- Verified the vector index using semantic search.

## Configuration

| Parameter | Value |
|-----------|-------|
| Embedding Model | all-MiniLM-L6-v2 (ONNX) |
| Chunk Size | 200 tokens |
| Chunk Overlap | 30 tokens |
| Embedding Dimensions | 384 |
| Embedding Batch Size | 32 |
| Vector Database | ChromaDB |
| Distance Metric | Cosine |
| Top-K | 3 |

## Technologies Used

- Python
- Pandas
- ChromaDB
- Hugging Face Tokenizers
- ONNX Runtime

## Results and Observations

A total of 6,775 chunks were generated and successfully
stored in a persistent ChromaDB collection.

The vector index was tested using semantic search.
The retrieved chunks were related to the query topic,
although some did not directly answer the question.

This provides a baseline for future retrieval improvements.

## Output

- Cleaned documents
- Token-based text chunks
- Semantic embeddings
- Persistent vector database
- Working vector index

## Next Steps

- Retrieve relevant context for user queries.
- Integrate retrieved context with an LLM.
- Generate answers grounded in the retrieved documents.
- Evaluate retrieval and answer quality.
