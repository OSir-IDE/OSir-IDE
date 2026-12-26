## Hi, I'm Orfeo 👋

MSc student in **Data Science and Management** at LUISS Guido Carli, Rome (BSc in Economics and Management, LUISS).

I like to investigate: to understand how a phenomenon works and to represent it as faithfully as possible.
Data is, to me, the closest path to the truth when read carefully, and AI is the innovation that fascinates me most.
I care about results that hold up: rules fixed in advance, LLM outputs checked against facts, numbers that can be traced back to a script.

- 🛠️ **Programming:** Python
- 📊 **Used in my projects:** pandas · NumPy · scikit-learn · statsmodels · Optuna · pytest
- 🤖 **GenAI:** LLMs (Hugging Face Transformers, Ollama) · LangGraph · MCP · RAG · LLM evaluation
- 🧰 **Tools:** Git · Docker · Jupyter · Streamlit · Tableau · D3.js · Bloomberg Terminal · WRDS
- 🌍 Italian (native) · English (C2)

### Featured projects

| Project | What it is | Stack |
| --- | --- | --- |
| [**health-agent**](https://github.com/OSir-IDE/health-agent)<br>[demo](https://osir-ide.github.io/health-agent/) · [article](https://osir-ide.github.io/health-agent/article.html) | Turns my Garmin data into a daily health report and news digest on Telegram, with a local LLM. Used every day. Now also a tool-calling agent over MCP, compared with the fixed pipeline on 60 questions with rules fixed in advance: no visible difference on the 36 questions both can handle, 24/24 against 0/24 on those that need several steps or a search across months or weeks. Synthetic data, descriptive results. | Python, LangGraph, MCP, Ollama, LLM evaluation, pytest |
| [**gpu-scheduling-paper**](https://github.com/OSir-IDE/gpu-scheduling-paper) | Can software defer AI-chip purchases? Trace-driven simulation of an 8×H100 LLM serving cluster on real inference traffic. Queue scheduling saved no GPUs; pooling three models on a shared cluster needed 23% fewer in the idealised case. Group project. | Python, discrete-event simulation, queueing, forecasting |
| [**rag-verifier**](https://github.com/OSir-IDE/rag-verifier) | Checks whether a claim is supported or contradicted by a text. The LLM only decides whether the two are about the same thing; deterministic code compares the values. Preregistered evaluation: 43/52 correct on the claims it is built for (95% CI 70–91%), 36/52 for the LLM asked directly (56–80%); on other claims the LLM alone did better (35/50 against 18/50). Descriptive results, limits in the repo. | Python, Transformers, Qwen2.5-7B, CrossEncoder, pytest |
| [**Italian food market entry (NYC)**](https://github.com/OSir-IDE/Accenture-italian-food-market-entry-nyc) | Consulting case brought by **Accenture** and presented to their team: where and how an Italian food brand should open its first NYC store, from 172 Manhattan restaurants, regression and geospatial analysis. | pandas, statsmodels, folium |

### Group projects (in teammates' repositories)

- [**Yapper**](https://github.com/Hugorrot/language-tutor) (LUISS, AI Frontiers, 2026): voice language tutor that remembers the learner's mistakes and turns them into flashcards. FastAPI, SQLite, Chroma, OpenAI API.
- [**Classical pipeline vs multi-agent system**](https://github.com/qtedd/reply-classical-vs-multiagent-813641) (LUISS × Reply, 2026): the same airport-transit anomaly detection task built twice, with classical machine learning and with local LLM agents, then compared.

### Other work (code not public yet)

- **What Measures, What Earns, What Replicates** (working paper, 2026, not peer reviewed): 146 tests of AI in markets, with rules fixed before seeing the results. Models helped rank crash risk, but lost 17 of 22 comparisons on returns.
- **Customer segmentation** (LUISS × Jakala, 2026): 21,012 customers of a fashion retailer, K-Means tuned with Optuna, delivered with a Streamlit dashboard.
- **Radio LUISS recorder**: web app the news team uses to schedule and download show recordings, with a "speech only" version (music removed by an audio model).
