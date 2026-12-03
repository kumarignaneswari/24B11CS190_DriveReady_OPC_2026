# Sweet Crumbs – Multi-Agent Bakery Assistant

An AI-powered bakery assistant built using **LangChain, LangGraph, Groq, ChromaDB, and Telegram**. It handles customer enquiries, processes cake orders, prepares marketing posts, and requests owner approval before confirming orders.

## Features

- **Sales Agent:** Answers customer questions and collects cake-order details.
- **Marketing Agent:** Generates short Instagram marketing posts.
- **Owner Approval:** Uses LangGraph interrupts for human approval.
- **Operations:** Saves approved orders and generates invoices.
- **FAQ Search:** Retrieves bakery policies using ChromaDB.
- **Price and Hours Tools:** Provides menu prices and opening hours.
- **Telegram Bot:** Allows customers to interact with the assistant and owners to approve or decline orders.
- **Logging:** Records application activity in `team.log`.

## Technologies Used

- Python
- LangChain
- LangGraph
- Groq LLM (`openai/gpt-oss-120b`)
- Pydantic
- ChromaDB
- python-telegram-bot
- CSV
- Python Logging

## Project Structure

```text
sweet-crumbs/
├── main.py
├── team.py
├── tools.py
├── telegram_bot.py
├── .env
├── requirements.txt
├── team.log
└── data/
    ├── orders.csv
    └── chroma/
```

## Setup

### 1. Install dependencies

```bash
pip install langchain langchain-core langchain-groq langgraph pydantic python-dotenv chromadb python-telegram-bot
```

### 2. Configure environment variables

Create a `.env` file:

```env
GROQ_API_KEY=your_groq_api_key
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
OWNER_CHAT_ID=your_telegram_chat_id
```

### 3. Run the terminal application

```bash
python main.py
```

### 4. Run the Telegram bot

```bash
python telegram_bot.py
```

## Workflow

1. A customer sends a message.
2. The Sales Agent answers questions and collects order details.
3. The Marketing Agent can generate promotional content for owner requests.
4. The order is checked for completeness and its total price is calculated.
5. LangGraph pauses the workflow and requests owner approval.
6. The owner approves or declines through the terminal or Telegram.
7. Approved orders are saved in `data/orders.csv`.
8. The customer receives the order confirmation and invoice.

## Human-in-the-Loop

LangGraph's `interrupt()` pauses order processing until the owner responds. The workflow resumes using `Command(resume=...)`.

## Purpose

This project demonstrates AI agents, tool calling, structured output, multi-agent workflows, RAG-based FAQ retrieval, persistent vector storage, human-in-the-loop approval, and Telegram bot integration.
