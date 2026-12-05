# 🧠 Agentic AI — End-to-End Implementations

A structured collection of hands-on notebooks and Python projects covering the core building blocks of modern **Agentic AI** systems — from Async Python and Pydantic validation to single-agent LangChain apps, multi-agent research pipelines, and stateful LangGraph workflows.

## 📂 Repository Structure

| Module | Topic | Key Files |
| :--- | :--- | :--- |
| **1. Asynchronous Programming** | Non-blocking Python (`asyncio`) fundamentals for concurrent LLM & tool calls | `1-Asynchronous Programming/asynchronous.ipynb` |
| **2. Pydantic Validation** | Structured schemas, data validation, and type-safe agent outputs | `2-Pydantic-Validation/pydantic for Agent.ipynb` |
| **3. LangChain Single Agent** | Tool-calling single-agent app & interactive demo | `3-Langchain-Single-Agent/app.py`, `research/agent_demo.ipynb` |
| **4. Multi-Agent Research System** | Autonomous multi-agent pipeline for researching, writing, and evaluating reports | `4-LangChain-Multi-Agent-Research-System/` (`main.py`, `app.py`, `src/`) |
| **5. LangGraph Workflows** | Stateful graph workflows covering prompt chaining, moderation, iterative loops, persistence, HITL, subgraphs, guardrails, and an agentic chatbot | `5-LangGraph-Code/` (`1_Temperature_Conversion_workflow.ipynb` → `12_subgraph_shared.ipynb`, `Agentic-Chatbot-using-LangGraph/`) |

## 🚀 Getting Started

```bash
git clone https://github.com/MostafaRabea1212/AgenticAI.git
cd AgenticAI
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Each sub-project (`3-Langchain-Single-Agent`, `4-LangChain-Multi-Agent-Research-System`, `5-LangGraph-Code`) also includes its own `requirements.txt` for isolated setup.

## 🛠️ Tech Stack

- **Frameworks:** LangChain, LangGraph
- **Language & Validation:** Python, AsyncIO, Pydantic
- **Environment:** Jupyter Notebooks

## 👤 Author

**Mostafa Rabea Shabaan** — [Portfolio](https://mostafarabea1212.github.io) · [GitHub](https://github.com/MostafaRabea1212)
