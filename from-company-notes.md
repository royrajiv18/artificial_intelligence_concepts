RAG - Retrieval Augmented generation
- RAG grants LLMs access to external knowledge sources
- Reduces hallucinations and enables access to its own sources
- Relies on embeddings, which capture relationships b/w parts of text
- Uses semantic search to summarize and answer user questions

Introduction to Embeddings and Similarity search
- Embeddings
- An embedding model transforms text into a vector represented in a high dimensional space
- Similar words in the text have corresponding vectors close together in this space
- ML models are trained on large amounts of text data to create those embeddings
- One of the first embedding model was Word2Vec
Similarity Scoring
- Embeddings are only meaningful when compared with other embeddings in the same space
- Similarity search calculates the degree of similarity
    -- cosine similarity focuses on the direction of the vectors
    -- Inner product(dot product) considers both direction and magnitude of the vectors
    -- Squared Euclidean distance(L2 squared) measures the straight line distance b/w the vectors
