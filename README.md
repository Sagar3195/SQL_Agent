# SQL Agent Chatbot (LangChain + Groq + SQLite)

A simple **SQL Agent Chatbot** built using LangChain, langchain-groq, and a SQL database (default: SQLite).
The agent automatically converts natural language questions into SQL queries, executes them, and generates conversational, context-aware responses using an LLM.

🚀 Features

- 🔗 LangChain SQL Agent for automatic SQL query generation

- 🤖 Groq LLM (LLama-3 / Mixtral / Gemma) via langchain_groq

- 🗄️ SQL database support — works with SQLite, PostgreSQL, MySQL, etc.

- 🔍 Natural language → SQL → Final Answer pipeline

- 🧠 Automatically retrieves structured data from your database

- 💬 Conversational responses powered by Groq’s ultra-fast inference

- ⚙️ Easy configuration using environment variables (.env)

📚 Libraries Used

- langchain

- langchain_groq

- langchain-community

- python-dotenv

🛠️ Setup and Installation

1️⃣ Clone the Repository

```bash
git clone <repository_url> # Replace with actual repository URL if available
cd <repository_name> # Repository Name
```

2️⃣ Create a Conda or Virtual Environment

```bash
# Create a new conda environment named 'sqlagent' with Python 3.11 (or your preferred version and your environment name)

conda create -n sqliterag python=3.11 -y

Or using venv:

python -m venv sqlagent
source sqlagent/bin/activate

```
### Activate the environment

```bash
conda activate sqliterag
```

3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

🔐 Environment Variables

Create a .env file in the project directory:

```bash
GROQ_API_KEY=your_groq_api_key
```

🧠 How It Works

1. User enters a natural language query.

2. LangChain SQL Agent uses the Groq LLM to convert the question → SQL query.

3. The agent executes the SQL against your database.

4. Query results are interpreted by the LLM.

5. User receives a natural, friendly response.



