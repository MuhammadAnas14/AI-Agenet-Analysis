# 🧠 AI Data Analyst — Natural Language to SQL

An AI-powered data analyst built with **FastAPI**, **LangChain**, and **Groq LLMs**.  
This service enables users to ask questions in plain English (or other natural language), which are then translated into optimized SQL queries and executed against a **PostgreSQL** database. The result: actionable insights without writing a single line of SQL.

---

## 🔍 Overview

- Accepts natural language input such as:  
  > *“Show me the 5 users with the most logins this month.”*

- Uses **LangChain Agents** and **Groq’s LLaMA3** models to:
  1. Parse intent from the query  
  2. Generate safe, efficient SQL  
  3. Run the query on PostgreSQL  
  4. Return both the raw data and an AI-generated explanation

- Designed for **dashboards, analytics platforms, and internal tools** where non-technical users need data-driven answers quickly.

---

## 🛠 Tech Stack

- **FastAPI** — lightweight backend API  
- **PostgreSQL** — relational data storage  
- **SQLAlchemy** — ORM & database connection layer  
- **LangChain** — orchestrating AI agent reasoning and SQL generation  
- **Groq (LLaMA3)** — high-performance LLM powering natural language → SQL translation  
- **Docker** — containerized PostgreSQL for easy setup  
- **python-dotenv** — secure environment variable management  

---

## ✨ Key Features

- ⚡ **Natural Language Interface** — ask questions instead of writing SQL  
- 🧩 **AI-Powered SQL Generation** — intelligent query building with context awareness  
- 🔒 **Safe Execution** — controlled SQL execution through SQLAlchemy  
- 📊 **Actionable Responses** — results are formatted into human-friendly summaries  
- 🚀 **Fast & Scalable** — built with FastAPI and Groq hardware acceleration  

---

## 🚀 Getting Started

### 1. Clone and install dependencies
```bash
git clone https://github.com/yourusername/ai-data-analyst.git
cd ai-data-analyst
pip install -r requirements.txt
