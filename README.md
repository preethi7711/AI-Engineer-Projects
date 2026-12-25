# AI Engineering | LLMs, RAG & Agentic Systems

Practical implementations of modern AI system architectures — from token-budgeted LLM inference and vector-based retrieval to stateful agents, self-refining workflows and multi-agent orchestration.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C)
![Groq](https://img.shields.io/badge/Groq-F55036)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1)

## Technical Implementations

| Module | Engineering Concepts |
|---|---|
| [LLM Chatbot](chat_bot.py) | Streaming inference, context-window management, conversation summarization, token budgeting and cost estimation |
| [Zero-Shot Classifier](sentiment_analysis.py) | Local NLI-based classification using DistilBERT |
| [Semantic Search](embedding.py) | Dense vector embeddings, MiniLM, cosine similarity and semantic retrieval |
| [RAG Pipeline](rag.py) | Token-aware chunking, ChromaDB persistence, MD5-based deduplication and citation-grounded generation |
| [Tool-Calling Agent](agent.py) | Dynamic tool invocation, Tavily search and conversational state |
| [Persistent Memory](checkpointers.py) | PostgreSQL checkpointing, thread isolation and summarization middleware |
| [Self-Refining Workflow](graph.py) | LangGraph state management, conditional edges and evaluator-driven revision loops |
| [Multi-Agent Orchestration](multi_agent.py) | Supervisor-worker architecture and specialized agent delegation |
| [Structured Generation](prompt_template.py) | JSON Schema-constrained inference and typed information extraction |
| [Schema Validation](pydantic_validation.py) | Pydantic models, type enforcement and data validation |

## Architecture Patterns

```text
RAG         : Document → Chunking → Embeddings → Vector Search → LLM
Agent       : Query → Tool Selection → Execution → Response
Memory      : Agent → Checkpointer → PostgreSQL → State Recovery
LangGraph   : Generate → Evaluate → Refine → Terminate
Multi-Agent : Supervisor → Specialized Agents → Aggregated Response
```

## Quick Start

```bash
pip install pipenv
pipenv install
```

Configure `.env`:

```env
GROQ_API_KEY=
HF_TOKEN=
TAVILY_API_KEY=
DATABASE_URL=
```

Run an implementation:

```bash
pipenv run python rag.py
```

## Engineering Focus

`Context Engineering` · `Semantic Retrieval` · `Inference Cost Management` · `Stateful Agents` · `Conditional Orchestration` · `Structured Generation` · `Persistent Memory`

---

**Preethi S** | AI Engineering & Intelligent Systems

Foundational implementations developed through hands-on experimentation with the NeonLearn AI Engineering course.