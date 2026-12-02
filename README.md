# Agents & RAG Lab

A hands-on lab for building an agent and then adding retrieval-augmented generation (RAG). Everything runs locally with [LangGraph](https://langchain-ai.github.io/langgraph/) and [Ollama](https://ollama.com).

## Setup

```bash
brew install ollama && ollama serve       # or install from ollama.com
ollama pull qwen3:4b-instruct             # chat model (or qwen3:14b)
ollama pull qwen3:4b                      # thinking model, used in section 2
ollama pull nomic-embed-text              # embedding model

python3 -m venv .venv && source .venv/bin/activate
pip install langgraph langchain-ollama numpy jupyter
jupyter notebook agents_rag_lab.ipynb
```

## Contents

- `agents_rag_lab.ipynb`: the lab, in two parts
  - **Agents:** the LLM on its own, reasoning vs. no reasoning, state, short- and long-term memory, context management, a summarization node, tools, and the agent harness
  - **RAG:** why RAG is needed, embeddings and distance metrics, RAG over a docs site, and RAG as an agent tool
  - **Practice:** build an MkDocs guide agent with a RAG tool and a `get_time` tool (last section)
- `handbook/`: a small MkDocs site for a fictional company. It's the knowledge base the RAG part searches.
