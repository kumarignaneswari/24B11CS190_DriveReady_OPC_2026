# Sweet Crumbs – Multi-Agent AI Bakery Management System

An Agentic AI-powered bakery management system built using **LangChain, LangGraph, Groq, ChromaDB, Telegram, Google Sheets, and Gmail**.

The system uses multiple specialized agents coordinated by a Supervisor Agent to handle customer enquiries, cake orders, marketing requests, and business operations.

## Features

- **Supervisor Agent:** Routes requests to the appropriate specialized agent.
- **Sales Agent:** Answers customer questions, checks prices and collects cake orders.
- **Marketing Agent:** Generates promotional Instagram posts.
- **Operations Agent:** Saves approved orders and generates invoices.
- **Owner Approval:** Uses LangGraph human-in-the-loop interrupts.
- **FAQ Retrieval:** Searches bakery policies using ChromaDB.
- **Google Sheets Integration:** Stores approved orders in Google Sheets, with CSV fallback.
- **Gmail Integration:** Sends invoice emails.
- **Telegram Bot:** Allows customers to place orders and owners to approve or decline them.
- **Logging:** Records application activities and errors in `team.log`.

## Technologies Used

- Python
- LangChain
- LangGraph
- Groq LLM (`openai/gpt-oss-120b`)
- Pydantic
- ChromaDB
- Telegram Bot API
- Google Sheets API (`gspread`)
- Gmail SMTP
- CSV
- Python Logging

## Project Structure

```text
sweet-crumbs/
├── main.py
├── agents.py
├── team.py
├── tools.py
├── telegram_bot.py
├── credentials.json
├── .env
├── requirements.txt
├── team.log
└── data/
    ├── orders.csv
    └── chroma/
```

## Environment Configuration

Create a `.env` file:

```env
GROQ_API_KEY=your_groq_api_key
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
OWNER_CHAT_ID=your_telegram_chat_id
OWNER_EMAIL=owner@example.com
GMAIL_ADDRESS=your_gmail_address
GMAIL_APP_PASSWORD=your_gmail_app_password
SHEET_ID=your_google_sheet_id
```

Keep API keys, passwords, and `credentials.json` private. Do not upload them to GitHub.

## Installation

Install the required packages:

```bash
pip install langchain langchain-core langchain-groq langgraph pydantic python-dotenv chromadb python-telegram-bot gspread google-auth
```

Configure:
1. Groq API credentials.
2. Telegram bot token and owner chat ID.
3. Google Sheets service-account credentials and spreadsheet access.
4. Gmail App Password.

## Run the Application

**Terminal-based application:**

```bash
python main.py
```

**Telegram bot:**

```bash
python telegram_bot.py
```

## Workflow

1. Customer sends a message.
2. Supervisor Agent identifies the required task.
3. Sales Agent handles enquiries and prepares complete orders.
4. Marketing
