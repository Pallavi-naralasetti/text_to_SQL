# Text-to-SQL RAG Chatbot
It's a backend **Text-to-SQL Retrieval-Augmented Generation (RAG)** pipeline built with **LangChain**, **Google Gemini**, and **MySQL**. Instead of writing queries by hand, you ask a question in plain English—the system inspects the live database schema, writes the SQL query behind the scenes, runs it against MySQL, and replies with a clear natural-language answer. To make sure the model wasn't hallucinating columns or writing broken joins, I also built an automated evaluation suite using **RAGAS** to benchmark its retrieval precision, SQL accuracy, and safety.

## Table of Contents
- [How It Works](#how-it-works)
- [Architecture](#architecture)
- [Database Schema](#database-schema)
- [Getting Started](#getting-started)
- [Example Usage](#example-usage)
- [RAGAS Evaluation & Benchmarks](#ragas-evaluation--benchmarks)
- [Future Improvements](#future-improvements)

## How It Works

Instead of dumping an entire database into the prompt, the pipeline splits the task into two focused LangChain steps (`sql_chain` and `full_chain`):

1. **Dynamic Schema Inspection (`get_schema`):** Connects to MySQL via SQLAlchemy (`SQLDatabase`) and grabs the `CREATE TABLE` definitions along with 2 sample rows per table so the model understands foreign-key relationships and formatting.
2. **SQL Generation (`sql_chain`):** Combines the schema and the user's question into a strict prompt for **Google Gemini (`gemini-3.5-flash-lite`)**. A custom regex cleaner (`clean_sql`) strips any markdown backticks so only raw, executable SQL moves forward.
3. **Execution & Synthesis (`full_chain`):** Runs the generated query on MySQL (`run_query`) and passes the question, SQL query, and raw rows back into Gemini to generate a clean, human-friendly response.

---

## Database Schema

I tested this against a normalized 6-table SaaS subscription database (`saas_analytics`) running locally on MySQL (`127.0.0.1:3306`):

* **`accounts`** — Customer organization profiles
* **`users`** — Individual user records linked to accounts
* **`plans`** — Subscription tiers and pricing details
* **`subscriptions`** — Active, trial, and canceled plan assignments
* **`invoices`** — Billing history and payment statuses (`paid`, `pending`, etc.)
* **`churn_events`** — Cancellation logs and account churn tracking

---

## Getting Started

### 1. Clone the Repository
```bash
git clone [https://github.com/Pallavi-naralasetti/text_to_SQL.git](https://github.com/Pallavi-naralasetti/text_to_SQL.git)
cd text_to_SQL

### 2. Install Dependencies
```bash
pip install langchain langchain-core langchain-community langchain-google-genai langchain-huggingface sqlalchemy pymysql python-dotenv ragas sentence-transformers datasets pandas
```
*(Or run `pip install -r requirements.txt` if you've added a requirements file.)*

### 3. Add Your Own Credentials

You will need your own Google Gemini API key and a running MySQL database. Create a .env file in the root folder and add your credentials there (GOOGLE_API_KEY, MYSQL_USER, MYSQL_PASSWORD, MYSQL_HOST, MYSQL_PORT, MYSQL_DB).

### 4. Run the Notebook
Open `text_to_sql.ipynb` in VS Code or Jupyter Notebook and run the cells from top to bottom to test queries and reproduce the RAGAS evaluation table.

---

## Example Usage

```python
answer = full_chain.invoke({"question": "How many users are in the database?"})
print("Chatbot Answer:", answer)
```

* **Generated SQL:** `SELECT COUNT(*) FROM users`
* **Chatbot Answer:** `There are 119 users in the database.`

## RAGAS Evaluation & Benchmarks

Rather than relying on manual spot-checks, I evaluated the pipeline on a 5-question ground-truth SaaS dataset covering single-table counts, multi-table revenue joins, and churn filtering. I used `gemini-3.5-flash-lite` as the LLM judge paired with local Hugging Face embeddings (`sentence-transformers/all-MiniLM-L6-v2`):
![RAGAS Evaluation Results](image.png)

## Future Improvements
* **Read-Only Guardrails:** Add regex query validation (`SELECT`-only) and a dedicated read-only MySQL user before exposing the pipeline to external users.
* **Web Interface:** Wrap `full_chain` in a lightweight Streamlit or FastAPI app for browser-based querying.
