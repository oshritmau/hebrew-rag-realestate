# Roadmap – Hebrew Real-Estate RAG (0-$)

- [ ] **BOOT** – Create GitHub repo with MIT license, Python .gitignore, and README.
- [ ] **DATA** – Download and clean Israel real-estate transactions CSV → Parquet.
- [ ] **EDA**  – Exploratory data analysis (Pandas + Matplotlib).
- [ ] **INDEX** – Embed chunks with `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` and build a FAISS index.
- [ ] **RAG**  – Connect Hebrew-Mistral-7B via HuggingFace free inference API and implement a basic retrieval-augmented chain.
- [ ] **UI**   – Build a Streamlit chat front-end and deploy on HuggingFace Spaces (free CPU tier).
- [ ] **EVAL** – Manually craft ~50 questions, measure Exact-Match / F1, log latency.
- [ ] **README** – Add project description, quick-start steps, and an animated GIF demo.
