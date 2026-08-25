# Deep Research Agent 🤖🔍

[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![LangGraph](https://img.shields.io/badge/LangGraph-0.2.57+-green.svg)](https://github.com/langchain-ai/langgraph)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.35+-FF4B4B.svg)](https://streamlit.io/)

A production-ready, multi-agent autonomous research system built with **LangGraph** and **LangChain**. Four specialized AI agents collaborate to conduct deep, comprehensive research on any topic, generating detailed citation-backed reports with credibility scoring and quality metrics.

**Supports:** Local models (Ollama, llama.cpp) and Cloud APIs (Google Gemini, OpenAI)

---

## 📋 Table of Contents

- [Features](#features)
- [Architecture & Workflow](#architecture--workflow)
- [Installation & Setup](#installation--setup)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [Key Components](#key-components)
- [License](#license)
- [Contact](#contact)

---

## ✨ Features

### Core Capabilities

| Feature | Description |
|---------|-------------|
| **Multi-Agent Architecture** | Four specialized autonomous agents orchestrated by LangGraph's StateGraph |
| **Autonomous Research** | Search agent dynamically decides search queries, web sources, and extraction depth |
| **Credibility Scoring** | Automatic source credibility evaluation (0-100 score) based on domain authority |
| **Quality Validation** | Section-level quality validation with retry logic and exponential backoff |
| **Multi-Format Export** | Export generated research reports in Markdown, HTML, and plain text |
| **LLM Usage Tracking** | Real-time monitoring of API calls, input/output token usage, and costs |
| **Research Caching** | 7-day TTL file-based caching with MD5 topic hashing |
| **Web Interface** | Interactive Web UI with real-time stage progress indicators |

### Production-Ready Engineering

| Feature | Description |
|---------|-------------|
| **Circuit Breaker** | Automatic failure detection and recovery for external search APIs |
| **Connection Pooling** | Persistent HTTP/2 connection handling via `httpx` |
| **Checkpointing** | Workflow state persistence with SQLite for crash recovery |
| **Typed Exceptions** | Domain-specific exception hierarchy for clear debugging |
| **Dependency Injection** | Testable, modular agent design with injectable LLMs |

---

## 📐 Architecture & Workflow

### Multi-Agent Flow Diagram

![Deep Research Agent Flow Diagram](assets/flow.png)

### System Architecture

![Deep Research Agent Architecture](assets/Lucid%20chart.png)

### Agent Roles & Responsibilities

1. 🎯 **ResearchPlanner**:
   - Analyzes research queries and generates targeted SMART sub-objectives.
   - Formulates focused search queries covering different facets.
   - Outlines structured report sections.

2. 🔍 **ResearchSearcher (Autonomous Agent)**:
   - LangChain-powered autonomous search agent using `create_agent()`.
   - Dynamically executes web search and content extraction tools.
   - Evaluates and filters sources based on credibility scoring thresholds.

3. 🧠 **ResearchSynthesizer**:
   - Aggregates gathered search findings and synthesizes key insights.
   - Prioritizes high-credibility sources and resolves conflicting info.

4. ✍️ **ReportWriter**:
   - Drafts structured report sections with academic rigor.
   - Formats inline citations and generates full reference lists (APA, MLA, IEEE).

---

## ⚡ Installation & Setup

### Prerequisites
- Python 3.11+
- API keys for LLM providers (Google Gemini or OpenAI) or Local LLM setup (Ollama / llama.cpp)

### Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/Vivek-Tippireddy/deep-research-agent.git
cd deep-research-agent

# 2. Create and activate virtual environment
python -m venv .venv
# On Windows:
.venv\Scripts\activate
# On Linux/macOS:
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure Environment Variables
cp .env.example .env
# Edit .env and add your API keys (e.g. GEMINI_API_KEY or OPENAI_API_KEY)
```

---

## 💻 Usage

### Command Line Interface (CLI)

```bash
# Interactive mode
python main.py

# Direct query mode
python main.py "Impact of quantum computing on modern cryptography"
```

### Web Interface (Streamlit / Chainlit UI)

```bash
python app.py
```

---

## 📁 Project Structure

```
deep-research-agent/
├── src/
│   ├── config.py             # Pydantic configuration management
│   ├── state.py              # State models (ResearchState)
│   ├── agents.py             # Agent implementations with DI
│   ├── graph.py              # LangGraph workflow & checkpointing
│   ├── callbacks.py          # Progress callback system
│   ├── llm_tracker.py        # Token & cost tracking
│   ├── exceptions.py         # Domain-specific exceptions
│   ├── prompts/              # Extracted prompt templates (Planner, Searcher, Writer)
│   └── utils/                # Web tools, credibility scorer, citations, caching
├── assets/                   # Architecture diagrams & media
├── outputs/                  # Generated research reports
├── main.py                   # CLI entry point
├── app.py                    # Web UI application
├── requirements.txt          # Python dependencies
├── pyproject.toml            # Project metadata
├── .env.example              # Environment variables template
├── LICENSE                   # MIT License
└── README.md
```

---

## 📄 License

Distributed under the MIT License. See [LICENSE](LICENSE) for details.

---

## 👨‍💻 Author

**Vivek Tippireddy**
- **GitHub**: [@Vivek-Tippireddy](https://github.com/Vivek-Tippireddy)
- **Email**: [vivektippireddy@gmail.com](mailto:vivektippireddy@gmail.com)
