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
Indexing
- Comparing the query vector with every single vector in a database is inefficient
- Similarity search uses indexing to improve efficiency by grouping similar vectors
- Enables searches to focus on smaller areas where similar embeddings already exist
- Common indexing techniques: Inverted file indices and hierarchical navigable small words
Vector Databases
- Vector databases(VDB) simplify interactions with embeddings
- VDBs manage storage, retrieval and querying complexities
- Chroma is a user-friendly, open-source vector databses

