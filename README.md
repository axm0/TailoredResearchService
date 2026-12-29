# AlgoScholar

A research prototype for exploring arXiv papers. The project combines a
Streamlit interface, local similarity search and an Amazon Bedrock model.
The notebooks are the best starting point for reviewing the implementation.

## Follow a query

1. [Paper collection](AlgoScholar/arxivscraper.py) and the [saved datasets](AlgoScholar/ARXIV/)
   provide paper metadata and references.
2. The [retrieval module](AlgoScholar/AlgoScholar_v2.py) uses MiniLM
   embeddings and FAISS to select up to 15 matching records.
3. The model receives those records, the question and conversation history.
   The [Streamlit prototype](app.py) keeps up to five chat sessions.

See the [retrieval notebook](AlgoScholar/AlgoScholar_v2.ipynb) and
[reference graph experiment](AlgoScholar/graph.ipynb) for the individual
components.

## Environment and limits

The original deployment used SageMaker Studio and Bedrock in us-east-1.
The launch scripts depend on Studio metadata. Running the model requires
AWS access and may incur charges.

The archived web interface assumes a local stylesheet and module layout
that differ from this checkout. Its document loader also needs to be wired
to the bundled datasets before an end-to-end run. The date controls do
not currently filter retrieval. The notebooks and code document the
prototype, and the repository does not include a hosted service.
