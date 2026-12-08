Chat Constellation – AI-Powered Conversational Intelligence & Graph-Based Chatbot

- Developed an intelligent retrieval-based chatbot using Sentence Transformers (MiniLM-L6-v2) and TF-IDF, leveraging 13,118 conversations from the DailyDialog dataset and a retrieval index of 20,000 conversational pairs.
- Achieved 102.78% relative improvement in Recall@1, 59.03% improvement in Recall@5, and 65.93% improvement in Mean Reciprocal Rank (MRR) over the TF-IDF baseline through transformer-based semantic embeddings.
- Implemented emotion recognition and dialogue intent classification using class-weighted Logistic Regression and unigram–bigram TF-IDF features, achieving approximately 71% and 74% test accuracy, respectively.
- Engineered a dynamic conversation graph using NetworkX, directed acyclic graphs, semantic similarity, and PageRank to visualize contextual relationships, conversation branches, and influential conversational nodes.
- Built an interactive Gradio interface with real-time response retrieval, conversation branching, emotion and intent annotation, and Plotly-based graph visualization.
