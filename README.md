# AI Assistant for Investment: Agri-Tech Company Screening

A local Streamlit app that helps an analyst screen agri-tech companies. It loads factsheets, sector reports, news digests, financial and funding tables, builds a retrieval (RAG) index over them, and uses it for:

- **Chat** with answers grounded in the source documents (OpenAI if a key is set, local extractive answers otherwise), always showing the sources;
- **Scoring:** a 0–100 score per company across Financial, Technology, Market and ESG dimensions;
- **Monitoring alerts** from simple rules, with supporting text retrieved from the corpus;
- **Company notes** generated in Markdown.

**Stack:** Python, Streamlit, sentence-transformers + FAISS (TF-IDF fallback with scikit-learn), OpenAI Responses API, pandas.

The data is synthetic, built for a business case.

## Run

```bash
cd agri_screening_ai_app
pip install -r requirements.txt
streamlit run app.py
```

The full documentation (architecture, scoring formula, outputs) is in [`agri_screening_ai_app/README.md`](agri_screening_ai_app/README.md).
