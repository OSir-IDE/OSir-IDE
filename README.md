## Hi, I'm Orfeo 👋

**I like to investigate: to understand how a phenomenon works and represent it as faithfully as possible.**

I do it with data and, more and more, with AI. MSc student in Data Science and Management at LUISS Guido Carli, Rome, with a BSc in Economics and Management. When I evaluate a model, I fix the rules before I see the results, and I publish them even when they go against my idea.

[LinkedIn](https://www.linkedin.com/in/orfeo-sirianni/)

### Featured projects

| Project | What it is | Result |
| --- | --- | --- |
| [**health-agent**](https://github.com/OSir-IDE/health-agent)<br>[Demo](https://osir-ide.github.io/health-agent/) · [Article](https://osir-ide.github.io/health-agent/article.html) | A daily health report and news digest from my Garmin data, written with a local LLM. I use it every day. | Letting the model choose its own steps helped only on questions a fixed pipeline cannot express. Tested on 60 questions, synthetic data. |
| [**Dove studiare**](https://github.com/OSir-IDE/dove-studiare)<br>[Live site](https://osir-ide.github.io/dove-studiare/) (in Italian) | Compares 41 Italian university provinces on rent, fees, grants and daily life, using official open data. You choose what matters to you. Built with Claude Code. | The same space costs over three times as much in Milan as in Messina. Changing the weights can move half the provinces by more than 20 places, so there is no "official" ranking. |
| [**gpu-scheduling-paper**](https://github.com/OSir-IDE/gpu-scheduling-paper) | Can software delay buying AI chips? A simulation of an LLM serving cluster on real traffic. Group project, which I led. | Smarter queues saved no GPUs. Pooling three models on shared GPUs needed 23% fewer, in the idealised case. |
| [**rag-verifier**](https://github.com/OSir-IDE/rag-verifier) | Checks a claim against a text: the LLM matches the subject, code compares the values. | 43 of 52 right on the claims it is built for, 36 for the LLM alone. On other claims the LLM alone did better. |
| [**judging-in-parts**](https://github.com/OSir-IDE/judging-in-parts) | Do LLMs judge better when they break the decision into parts? A study of four open models, with rules fixed in advance. | On the main test, all four models became less accurate. On a second test, the loss did not recur in every model. |
| [**Italian food in NYC**](https://github.com/OSir-IDE/Accenture-italian-food-market-entry-nyc) | Where should an Italian food brand open its first New York store? Case by Accenture, presented to their team. Group project. | We recommended SoHo, after analysing 172 Manhattan restaurants. |

### More work

- [**Classical pipeline vs multi-agent system**](https://github.com/qtedd/reply-classical-vs-multiagent-813641) (group project, LUISS × Reply): the same anomaly detection task solved with machine learning and with local LLM agents.
- [**Yapper**](https://github.com/Hugorrot/language-tutor) (group project, LUISS): a voice language tutor that turns your mistakes into flashcards.
- **When Better Forecasts Do Not Pay** (single-author working paper, not peer reviewed, code not public yet): 148 tests of AI and simple rules in markets. Models helped where the answer can be checked, such as crash risk, but won only 5 of 22 comparisons on returns.
- **Customer segmentation** (LUISS × Jakala, code not public): 21,012 customers of a fashion retailer, with a Streamlit dashboard.
- **Radio LUISS**: I am Head of News & Information, and I built the web app the team uses to schedule and download show recordings (code not public).

### Open source

- [**python-garminconnect**](https://github.com/cyberjunky/python-garminconnect/pull/533): clarified in the docs which night the sleep and HRV methods return, after checking it on 14 days of my own data. Merged.

### Tools

**Main:** Python, pandas, scikit-learn, statsmodels, LangGraph, MCP, Hugging Face Transformers, Ollama, pytest, Git

**Also used:** Excel, NumPy, Optuna, Docker, Jupyter, Streamlit, Tableau, D3.js, Bloomberg Terminal, WRDS

**Learning:** SQL

**Languages:** Italian (native), English (C2)
