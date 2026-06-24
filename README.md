# Autonomous AI Sales Agent Platform

A production-ready, multi-agent customer engagement and sales automation platform built using **LiteLLM** and **LangChain**. This system leverages Retrieval-Augmented Generation (RAG) and specialized tools to automate product recommendations, answer customer queries, schedule technical consultations, and securely generate checkout links via Stripe.

---

## 🚀 Architecture Overview

The system uses an orchestrator-agent architecture designed to route customer requests dynamically to specific tools or specialized sub-agents based on conversation context.

```mermaid
graph TD
    User([Customer]) -->|Chat Interface| Agent[Autonomous Sales Agent]
    Agent -->|RAG Inquiry| Tool1[Store Info Tool / ChromaDB]
    Agent -->|Recommendation Engine| Tool2[Product Recommender]
    Agent -->|Calendar Scheduling| Tool3[Calendly Integrator]
    Agent -->|Payment Collection| Tool4[Stripe Payment Link Builder]
```

### System Flowchart
![AI Sales Agent Flowchart](docs/flow-chart.png)

---

## 🌟 Key Features

- **Dynamic Customer Engagement**: Powered by advanced LLMs to deliver natural, brand-aligned, and helpful conversations in real time.
- **Hybrid RAG Store Knowledge**: Leverages ChromaDB vector stores combined with BM25 keyword matching for context-aware Q&A on TechNerds business policies, services, and product guidelines.
- **Autonomous Product Recommendation**: Evaluates user criteria using a nested product recommendation subsystem to find exact product matches.
- **Automated Scheduling**: Integrates with Calendly API to instantly generate custom expert consultation booking links.
- **Secure Stripe Checkout**: Connects to the Stripe API to generate on-the-fly payment links directly in the chat interface.
- **Observability & Analytics**: Integrated Langsmith callbacks trace LLM performance, latency, and agent token usage.

---

## 🛠️ Technology Stack

- **Core Framework**: LiteLLM (supporting Groq Llama, Gemini Pro, OpenAI GPT, and Anthropic Claude models)
- **RAG & Search**: ChromaDB (Vector Search) + Rank-BM25 (Lexical Search)
- **Orchestration**: Custom ReAct Agent implementation
- **APIs & Integrations**: Stripe API, Calendly API
- **Monitoring & Observability**: Langsmith Tracing callback integration

---

## 📂 Project Directory Structure

```text
AI-Sales-agent/
├── docs/                      # Project assets & media
│   └── flowchart.png          # System architecture flowchart
├── files/                     # Raw documentation & source text for RAG
│   └── Docs.txt               # Store knowledge-base data
├── scripts/                   # System initialization & utility scripts
│   ├── create_database.py     # SQLite schema definition and setup
│   ├── create_index.py        # Vector index indexing script
│   ├── fetch_index.py         # RAG query validation script
│   └── products_list.py       # Catalog dataset definition
├── src/                       # Source codebase
│   ├── agents/
│   │   └── agent.py           # Core ReAct LLM Agent class
│   ├── prompts/
│   │   └── prompts.py         # System instructions & agent personas
│   └── tools/                 # Execution tools
│       ├── base_tool.py       # Base schema definitions for tools
│       ├── book_meeting.py    # Calendly API tool
│       ├── file_search.py     # RAG Search tool
│       ├── product_recommendation.py # Specialized recommendation tool
│       └── stripe_payment.py  # Stripe payment link creation tool
├── .env.example               # Template for environment configuration
├── database.db                # SQLite local store database
├── main.py                    # Main runtime entry point
└── requirements.txt           # Package dependencies
```

---

## ⚙️ Production Setup Guide

### 1. Prerequisites
- Python 3.9 or higher
- API credentials for:
  - Groq API (or other LiteLLM-supported provider)
  - Stripe API (Secret Key)
  - Calendly (Personal Access Token & Event Type UUID)

### 2. Installation
Clone the repository:
```bash
git clone https://github.com/gilish-tech/ai-sales-assistant.git
cd ai-sales-assistant
```

Initialize a clean virtual environment and install the required dependencies:
```bash
python -m venv venv
# On Windows
venv\Scripts\activate
# On macOS/Linux
source venv/bin/activate

pip install -r requirements.txt
```

### 3. Environment Configuration
Create a `.env` file in the root directory based on the provided template:
```env
CALENDLY_API_KEY=your_calendly_api_key
CALENDLY_EVENT_TYPE_UUID=your_calendly_event_id
STRIPE_API_KEY=your_stripe_api_key
GROQ_API_KEY=your_groq_api_key
# Optional Langsmith observability variables
LANGSMITH_API_KEY=your_langsmith_key
LANGSMITH_PROJECT=ai-sales-agent
```

### 4. Database & Index Initialization
Before launching the service, seed the product database and build the vector embeddings for the store knowledge base:

```bash
# Seed the SQLite products database
python scripts/create_database.py

# Create the vector indexes for RAG search
python scripts/create_index.py
```

### 5. Launch the Platform
Start the conversational sales agent console:
```bash
python main.py
```

---

## 🔬 Observability & Tracing

LiteLLM is configured to automatically dispatch telemetry to **Langsmith**. This provides immediate visibility into:
- System latency
- Direct tool execution outputs
- Dynamic model switching logs
- Detailed trace execution timelines

To enable, make sure your `.env` contains valid `LANGSMITH_` credentials.

---

## 🤝 Contribution Guidelines

This repository is maintained by **Gilbert** (also known as **Gilish**). Contributions to expand LLM tool definitions, support new vector databases, or add alternative booking services are welcome. Please open an issue or submit a pull request for consideration.

---

## 📧 Contact & Support

For queries or suggestions regarding the platform, feel free to reach out directly
