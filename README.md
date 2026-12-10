# Agentic Basic Chatbot

A modular chatbot built on a **LangGraph** state graph, with a **Streamlit** interface and **Groq**-hosted LLMs. It is the foundation that the [web search chatbot](https://github.com/Maher-Shamoon/End-to-End-Agentic-Chatbot-with-Web-Search) and [AI news summarizer](https://github.com/Maher-Shamoon/AI-News-Summarizer-End-to-End-) extend.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?logo=langchain&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Groq](https://img.shields.io/badge/LLM-Groq-F55036)

## Features

- Conversation logic defined as a LangGraph `StateGraph`, kept separate from the UI
- Model and use case selection from the sidebar, driven by a config file
- API key entered at runtime in a password field, never stored in the repo

## Workflow

```mermaid
flowchart LR
    S([Start]) --> C[chatbot] --> E([End])
```

## Getting started

```bash
git clone https://github.com/Maher-Shamoon/End-to-End-Agentic-Basic-Chatbot.git
cd End-to-End-Agentic-Basic-Chatbot
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

Enter a [Groq API key](https://console.groq.com/keys) in the sidebar and start chatting. Each message is answered independently; the app does not keep conversation history.

## Project structure

```
app.py                          Entry point
src/langgraphagenticai/
├── graph/graph_builder.py      Builds the LangGraph workflow for each use case
├── nodes/                      Graph node logic
├── state/state.py              Shared graph state
├── LLMS/groqllm.py             Groq LLM setup
├── tools/                      Agent tools
└── ui/                         Streamlit UI and its config (.ini)
```

## Author

**Shamoon Abbas**, AI Engineer · [LinkedIn](https://www.linkedin.com/in/shamoon-abbas) · [GitHub](https://github.com/Maher-Shamoon)
