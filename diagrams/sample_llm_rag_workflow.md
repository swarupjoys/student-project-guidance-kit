# Sample LLM / RAG Chatbot Workflow

```mermaid
flowchart LR
    A[Approved Documents] --> B[Text Extraction]
    B --> C[Chunking]
    C --> D[Embeddings]
    D --> E[(Vector Index)]
    F[User Query] --> G[Query Embedding]
    G --> E
    E --> H[Relevant Document Chunks]
    H --> I[LLM Response Generation]
    I --> J[Answer with Source Reference]
    J --> K[User Feedback]
    K --> L[Review and Improve Documents / Prompts]
```

## Explanation

This diagram shows a retrieval-augmented generation workflow. Approved documents are converted into searchable chunks. When a user asks a question, relevant chunks are retrieved and used to generate an answer with source reference.
