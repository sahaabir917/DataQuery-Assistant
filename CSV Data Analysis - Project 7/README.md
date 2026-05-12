# 📊 DataQuery Assistant

### _Conversational Data Analysis Powered by LLMs_

---

## 🧾 Project Description

**DataQuery Assistant** is an intelligent, conversational CSV analysis tool that lets you upload any CSV file and ask questions about your data in plain English — no SQL, no code required.

Built with **Streamlit** for the UI, **LangChain's Pandas DataFrame Agent** under the hood, and powered by **Groq's ultra-fast LLaMA 3.3 70B** model, the app translates your natural language queries into Python/Pandas operations, executes them, and returns clear, human-readable answers.

# Architecture

User uploads CSV file
↓
Streamlit frontend receives the file and user query
↓
CSV file is converted into a Pandas DataFrame
↓
LangChain Pandas DataFrame Agent is created
↓
Groq LLM processes the user’s natural language query
↓
Python REPL executes required DataFrame operations
↓
Agent generates the final answer
↓
Streamlit displays the response to the user

Whether you're exploring sales data, analyzing survey results, or digging into financial records, CSVision AI makes data analysis accessible to everyone.

### ✨ Key Features

- 📁 **Upload any CSV** — drag and drop your file directly in the browser
- 💬 **Ask in plain English** — no need to know Pandas or SQL
- ⚡ **Powered by Groq + LLaMA 3.3 70B** — blazing fast inference
- 🤖 **LangChain Pandas Agent** — generates and executes Python code behind the scenes
- 🔍 **Verbose mode** — optionally see the agent's reasoning steps in the terminal

---

## 🛠️ Installation & Setup

### Prerequisites

- Python **3.9+**
- A [Groq API key](https://console.groq.com/) (free tier available)

---

### Step 1 — Clone the Repository

```bash
git clone https://github.com/your-username/csvision-ai.git
cd csvision-ai
```

---

### Step 2 — Create a Virtual Environment

```bash
python -m venv venv

# Activate on macOS/Linux
source venv/bin/activate

# Activate on Windows
venv\Scripts\activate
```

---

### Step 3 — Install Dependencies

```bash
pip install -r requirements.txt
```

Or install manually:

```bash
pip install streamlit
pip install python-dotenv
pip install pandas
pip install langchain
pip install langchain-experimental
pip install langchain-groq
pip install langchain-openai
```

---

### Step 4 — Configure Environment Variables

Create a `.env` file in the project root:

```bash
touch .env
```

Add your API key(s) to the `.env` file:

```env
GROQ_API_KEY=your_groq_api_key_here

# Optional — only needed if switching to OpenAI
# OPENAI_API_KEY=your_openai_api_key_here
```

---

### Step 5 — Project Structure

Ensure your project folder looks like this:

```
csvision-ai/
│
├── app.py           # Streamlit frontend
├── utils.py         # query_agent function
├── .env             # API keys (never commit this!)
├── requirements.txt
└── README.md
```

---

### Step 6 — Run the App

```bash
streamlit run app.py
```

Then open your browser at `http://localhost:8501` 🚀

---

## 🚀 Usage

1. Launch the app with `streamlit run app.py`
2. Upload your `.csv` file using the file uploader
3. Type your question in the text area — for example:
   - _"What is the average age of passengers?"_
   - _"How many rows have missing values?"_
   - _"Which category has the highest sales?"_
4. Click **Generate Response** and get your answer instantly

---

## 📦 Dependencies Summary

| Package                  | Purpose                                |
| ------------------------ | -------------------------------------- |
| `streamlit`              | Web UI framework                       |
| `pandas`                 | DataFrame manipulation                 |
| `langchain-experimental` | Pandas DataFrame Agent                 |
| `langchain-groq`         | Groq LLM integration                   |
| `langchain-openai`       | OpenAI LLM integration (optional)      |
| `python-dotenv`          | Load environment variables from `.env` |

---

## ⚠️ Security Note

The Pandas DataFrame Agent executes **LLM-generated Python code** via a Python REPL tool. This is why `allow_dangerous_code=True` is required. Only use this app with **trusted CSV files** and in a **sandboxed environment**. Never expose it publicly without proper security measures.

---

## 📄 License

MIT License — feel free to use, modify, and distribute.

---

_Made with ❤️ using LangChain, Groq, and Streamlit_
