## Hi, I'm Orfeo 👋

MSc student in **Data Science and Management** at LUISS Guido Carli, Rome (BSc in Economics and Management, LUISS).

I like to investigate: to understand how a phenomenon works and to represent it as faithfully as possible.
Data is, to me, the closest path to the truth when read carefully, and AI is the innovation that fascinates me most.
I care about results that hold up: rules fixed in advance, LLM outputs checked against facts, numbers that can be traced back to a script.

- 🛠️ **Programming:** Python
- 📊 **Used in my projects:** pandas · NumPy · scikit-learn · statsmodels · Optuna · pytest
- 🤖 **GenAI:** LLMs (Hugging Face Transformers, Ollama) · LangGraph · RAG · LLM evaluation
- 🧰 **Tools:** Git · Docker · Jupyter · Streamlit · Tableau · D3.js · Bloomberg Terminal · WRDS
- 🌍 Italian (native) · English (C2)

### Featured projects

| Project | What it is | Stack |
| --- | --- | --- |
| [**health-agent**](https://github.com/OSir-IDE/health-agent) | Multi-step agent that turns my Garmin data into a daily health report and a personalized news digest on Telegram. Rules compute the facts, a local LLM only rewrites them, with checks on numbers and sources. Used every day. | Python, LangGraph, Ollama, embeddings, SQLite, pytest |
| [**gpu-scheduling-paper**](https://github.com/OSir-IDE/gpu-scheduling-paper) | Trace-driven simulation of an 8×H100 LLM serving cluster on real inference traffic: can scheduling, autoscaling and pooling defer GPU purchases? | Python, discrete-event simulation, queueing, forecasting |
| [**Italian food market entry (NYC)**](https://github.com/OSir-IDE/Accenture-italian-food-market-entry-nyc) | Consulting case brought by **Accenture** and presented to their team: where and how an Italian food brand should open its first NYC store, from 172 Manhattan restaurants, regression and geospatial analysis. | pandas, statsmodels, folium |

### Other work (code not public yet)

- **What Measures, What Earns, What Replicates** (working paper, 2026, not peer reviewed): 146 tests of AI in markets, with rules fixed before seeing the results. Models helped rank crash risk, but lost 17 of 22 comparisons on returns.
- **rag_verifier** (LUISS *AI Frontiers: LLMs*, 2026): Python package that checks whether a statement is supported or contradicted by a text (ranking model, local Qwen LLM, rule-based checks), with tests and versioned releases.
- **Customer segmentation** (LUISS × Jakala, 2026): 21,012 customers of a fashion retailer, K-Means tuned with Optuna, delivered with a Streamlit dashboard.
- **Radio LUISS recorder**: web app the news team uses to schedule and download show recordings, with a "speech only" version (music removed by an audio model).
