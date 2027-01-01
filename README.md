# LangChain Learning Lab

### Building practical applications with Large Language Models (LLMs)

A hands-on engineering repository focused on exploring **LangChain, LLM integrations, and Python-based AI application development**.

This repository serves as my technical learning lab for understanding how to connect language models with application logic, work with different model providers, and progressively build LLM-powered applications.

---

## 🎯 Objectives

- Understand the architecture and core abstractions of LangChain.
- Integrate different Large Language Model providers.
- Explore prompt engineering and structured model interactions.
- Learn how to build reusable LLM application components.
- Progress towards retrieval-augmented generation (RAG) and AI-powered applications.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | LLM application framework |
| LangChain Community | Community integrations |
| Google Gemini | LLM provider integration |
| Groq | LLM provider integration |
| OpenAI | LLM provider integration |
| Python Dotenv | Environment configuration |
| UV | Python dependency and environment management |

## 📚 Learning Roadmap

The repository is being developed incrementally around the following topics:

- [ ] LangChain fundamentals and architecture
- [ ] Chat models and model integrations
- [ ] Prompt templates and message handling
- [ ] Output parsers and structured responses
- [ ] Chains and LCEL
- [ ] Conversation history and memory patterns
- [ ] Document loading and text splitting
- [ ] Vector databases and embeddings
- [ ] Retrieval-Augmented Generation (RAG)
- [ ] Tool calling and agents
- [ ] Building practical LLM applications

*The checklist represents the learning roadmap, not a claim that every module is already implemented.*

## ⚙️ Getting Started

### Prerequisites

- Python 3.14 or later
- Git
- UV package manager
- API key for the model provider you intend to use

### 1. Clone the repository

```bash
git clone https://github.com/kishore2507ms/Langchain.git

cd Langchain
```

### 2. Install UV

```bash
pip install uv
```

### 3. Install dependencies

```bash
uv sync
```

### 4. Configure environment variables

Create a `.env` file in the project root.

Add the API keys for the providers you plan to use:

```env
GOOGLE_API_KEY=your_google_api_key
GROQ_API_KEY=your_groq_api_key
OPENAI_API_KEY=your_openai_api_key
```

Keep API keys private. Never commit `.env` files or expose credentials in source code.

### 5. Run the project

```bash
uv run langchain-learning-lab
```

## 📁 Project Structure

```text
Langchain/
│
├── src/
│   └── langchain_learning_lab/
│       └── __init__.py
│
├── .gitignore
├── pyproject.toml
├── uv.lock
└── README.md
```

The structure will evolve as individual learning modules and practical implementations are added.

## 🚀 Future Direction

The long-term objective is to move beyond basic LLM API calls and develop a deeper understanding of production-oriented AI application engineering, including:

- Context-aware AI applications
- RAG pipelines
- Agentic workflows
- External tool integrations
- Reliable and maintainable LLM application architectures

## 👨‍💻 Author

**Kishore M S**

Computer Science Engineering | AI & ML

Interested in Backend Engineering, Generative AI, LLM Applications, and High-Performance Software Systems.

- GitHub: [@kishore2507ms](https://github.com/kishore2507ms)
- LinkedIn: [Connect with me](https://www.linkedin.com/)

---

⭐ This repository documents my continuous learning and practical exploration of the LangChain ecosystem.
