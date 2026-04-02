# Intermediate Project Ideas

> 20 projects requiring solid ML + DL foundations. Designed for portfolios targeting junior/mid roles.

---

| # | Project | Dataset | Stack | What Makes It Stand Out |
|---|---------|---------|-------|------------------------|
| 1 | End-to-end ML pipeline: data → FastAPI → Docker → Cloud | Any Kaggle dataset | sklearn, FastAPI, Docker, Cloud Run | Full production deployment |
| 2 | BERT fine-tuned text classifier | HuggingFace any classification dataset | transformers, Trainer, Streamlit | HuggingFace Hub publish + model card |
| 3 | Named entity recognition system | CoNLL-2003 | spaCy or HuggingFace token classification | Custom NER for a domain (legal, medical) |
| 4 | Custom image classifier with transfer learning | Your own scraped dataset | PyTorch, ResNet50, Streamlit | Data collection pipeline + training + demo |
| 5 | YOLOv8 custom object detector | Roboflow dataset | ultralytics, Streamlit | Real-time webcam detection demo |
| 6 | Time series demand forecasting | [Store Sales Kaggle](https://kaggle.com/c/store-sales-time-series-forecasting) | LightGBM, statsmodels, Streamlit | Feature importance + forecast uncertainty bands |
| 7 | Movie recommendation system | MovieLens 1M | Surprise / LightFM, Streamlit | Two-stage: collaborative + content-based |
| 8 | Semantic search engine | Wikipedia dump or custom docs | Sentence-Transformers, FAISS, Streamlit | Top-K results with similarity scores |
| 9 | RAG document chatbot | PDF documents of your choice | LangChain, FAISS, Claude/OpenAI, Streamlit | RAGAS evaluation score in README |
| 10 | Medical image classifier | Chest X-Ray NIH (Kaggle) | PyTorch, ResNet, Grad-CAM visualisation | Grad-CAM attention maps showing what model sees |
| 11 | Customer lifetime value predictor | [Online Retail UCI](https://archive.ics.uci.edu/dataset/352/online+retail) | pandas, sklearn, XGBoost | RFM segmentation + CLV forecast |
| 12 | A/B test analyser tool | Synthetic data (generate it) | scipy, streamlit | Upload two CSVs, auto-run t-test + report |
| 13 | LLM-powered SQL query generator | Any database schema | Claude/OpenAI API, SQLite, Streamlit | Natural language → SQL → execute → show results |
| 14 | Audio emotion recognition | RAVDESS or CREMA-D | librosa, sklearn/PyTorch | Record microphone → predict emotion live |
| 15 | Multi-label article tagger | [Reuters-21578](http://www.daviddlewis.com/resources/testcollections/reuters21578/) | transformers, multi-label classification | Compare sigmoid vs softmax approaches |
| 16 | Anomaly detection system | [NAB (Numenta)](https://github.com/numenta/NAB) or KDD Cup 1999 | Isolation Forest, LSTM-AE, Streamlit | Alert dashboard when anomaly detected |
| 17 | Price elasticity modeller | Synthetic retail data | statsmodels, sklearn, plotly | Interactive price → demand visualisation |
| 18 | PDF table extractor + QA | PDFs of your choice | pdfplumber, LangChain, Streamlit | Extract tables → ask questions about them |
| 19 | MLflow experiment tracker dashboard | Any training experiment | MLflow, sklearn, Plotly | Side-by-side model comparison UI |
| 20 | Distributed data pipeline | NYC Taxi (large dataset) | DuckDB or PySpark, Prefect, Docker | Processing 10M+ rows efficiently |
