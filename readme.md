# 🦜 AI Data Analysis Assistant

> **An intelligent data analysis assistant powered by LLM Agents, capable of understanding natural language, selecting specialized tools autonomously, generating reports, answering analytical questions, and creating visualizations from CSV datasets.**

![Python](https://img.shields.io/badge/Python-3.11-blue)
![LangChain](https://img.shields.io/badge/LangChain-Agent-green)
![Groq](https://img.shields.io/badge/Groq-LLM-orange)
![Streamlit](https://img.shields.io/badge/Streamlit-App-red)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

# 📌 Overview

This project implements an **LLM-powered autonomous agent** capable of interacting with structured datasets using natural language.

Instead of relying on predefined menus or SQL queries, users simply ask questions such as:

- *"Generate a descriptive statistical report."*
- *"What is the average delivery time?"*
- *"Create a bar chart of average delivery time by weather."*

The agent reasons about the request, selects the most appropriate tool, executes it, and returns the final result.

This project demonstrates how Large Language Models can orchestrate specialized analytical tools to create a practical AI assistant for exploratory data analysis.

---

# 🚀 Features

## 📄 Automated Reports

Generate complete reports including:

- Dataset overview
- Data types
- Missing values
- Duplicate records
- Suggested preprocessing
- Descriptive statistics
- Analytical recommendations

---

## 🔍 Natural Language Data Analysis

Ask questions such as:

- Average values
- Counts
- Correlations
- Unique values
- Filters
- Aggregations

without writing a single line of Python.

---

## 📊 Intelligent Chart Generation

Create professional visualizations directly from natural language.

Supported visualizations include:

- Bar Charts
- Line Charts
- Scatter Plots
- Histograms
- Count Plots
- Box Plots
- Violin Plots

---

## 🤖 Autonomous Tool Selection

The agent decides which tool should solve each request.

Examples:

| User Request | Tool Selected |
|--------------|---------------|
| General information | Information Tool |
| Statistical report | Statistics Tool |
| Analytical question | Python Tool |
| Create a chart | Visualization Tool |

---

# 🏗️ System Architecture

```text
                        +------------------------+
                        |      Streamlit UI      |
                        +-----------+------------+
                                    |
                                    |
                                    ▼
                       +--------------------------+
                       |    LangChain ReAct Agent |
                       +------------+-------------+
                                    |
                +-------------------+------------------+
                |                   |                  |
                ▼                   ▼                  ▼
      Information Tool     Statistics Tool     Visualization Tool
                |                   |                  |
                +-------------------+------------------+
                                    |
                                    ▼
                        Python REPL Tool (Pandas)
                                    |
                                    ▼
                             Pandas DataFrame
```

---

# ⚙️ Agent Workflow

```text
User Question
      │
      ▼
Reasoning (LLM)
      │
      ▼
Select Best Tool
      │
      ▼
Execute Tool
      │
      ▼
Observe Result
      │
      ▼
Generate Final Answer
```

The project follows the **ReAct (Reasoning + Acting)** paradigm implemented through LangChain Agents.

---

# 🧠 Technologies

| Technology | Purpose |
|------------|----------|
| LangChain | Agent orchestration |
| LangChain Community | Community tools |
| LangChain Experimental | Python REPL Tool |
| LangChain Core | Core abstractions |
| Groq | LLM inference |
| Pandas | Data manipulation |
| Matplotlib | Visualization |
| Seaborn | Statistical graphics |
| Streamlit | User Interface |
| Python-dotenv | Environment configuration |

---

# 📦 Dependencies

```text
langchain==0.3.22
langchain-groq==0.3.2
langchain-core==0.3.50
langchain-experimental==0.3.4
langchain-community==0.3.20
pandas==2.2.3
tabulate==0.9.0
streamlit==1.44.1
matplotlib==3.10.1
seaborn==0.13.2
python-dotenv==1.0.1
```

---

# 🖥️ Interface

The application provides:

- CSV Upload
- Dataset Preview
- One-click Reports
- Natural Language Questions
- AI-powered Chart Generation

All interactions are performed through a simple Streamlit interface.

---

# 💡 Why is this project interesting?

This is **not a chatbot**.

It is an **AI Agent** capable of:

- reasoning,
- selecting tools,
- executing analytical workflows,
- generating Python dynamically,
- producing reports,
- creating visualizations,
- interacting with structured data autonomously.

It demonstrates the practical application of **Agentic AI** in Business Intelligence and Data Analytics.

---

# 🎯 Skills Demonstrated

- Agentic AI
- LLM Orchestration
- LangChain Agents
- Prompt Engineering
- Tool Calling
- Data Analysis
- Python Automation
- Interactive Dashboards
- Data Visualization
- Natural Language Interfaces

---

# 🔮 Future Improvements

This project was intentionally designed to be extensible.

Possible future enhancements include:

## 🧠 Multi-Agent Architecture

Instead of a single ReAct agent:

- Supervisor Agent
- Analytics Agent
- Visualization Agent
- Reporting Agent

using **LangGraph**.

---

## 📈 RAG Integration

Allow the assistant to answer questions using:

- PDFs
- Excel files
- Documentation
- Business manuals

through Retrieval-Augmented Generation.

---

## 🗄️ SQL Support

Enable direct interaction with:

- PostgreSQL
- SQL Server
- MySQL

using natural language.

---

## 📊 Advanced Visualizations

Support for:

- Plotly
- Interactive Dashboards
- Geographic Maps
- Sankey Diagrams
- Heatmaps

---

## 🧩 Modular Tool Registry

Transform every capability into reusable LangChain Tools.

---

## 🌐 API Deployment

Expose the assistant through:

- FastAPI
- Docker
- Kubernetes

for enterprise environments.

---

## ☁️ Cloud Deployment

Deploy using:

- Azure
- AWS
- OCI
- Google Cloud

---

# 📚 Learning Outcomes

Through this project I explored:

- Autonomous AI Agents
- ReAct prompting
- Tool Calling
- Prompt Engineering
- Dynamic code generation
- DataFrame interaction with LLMs
- Streamlit applications
- Agent orchestration using LangChain

---

# 🚀 Portfolio Impact

This project showcases the development of an **AI-powered autonomous analytical assistant**, combining Large Language Models with specialized tools to solve real-world data analysis tasks.

Rather than acting as a traditional chatbot, the system demonstrates **reasoning, decision-making, and autonomous execution**, highlighting practical expertise in:

- Artificial Intelligence
- Agentic Systems
- Data Analytics
- LLM Engineering
- Python Development

It reflects the type of intelligent applications increasingly adopted in modern analytics, business intelligence, and decision-support environments.

---

# 👨‍💻 Author

**Juan**

Industrial Engineer | AI Engineer | Data Science | Optimization | LLM Agents | LangChain