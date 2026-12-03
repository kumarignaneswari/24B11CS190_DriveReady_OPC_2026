# Bakery Order Agent

A simple Agentic AI application built using **LangGraph, LangChain, and Groq** to process cake orders and request owner approval before confirming them.

## Features
- Extracts order details from natural-language messages.
- Supports plum cake, chocolate cake, and cupcakes.
- Calculates the total order price.
- Pauses for owner approval using LangGraph interrupts.
- Saves approved orders into a CSV file.
- Declines orders when the owner rejects them.

## Project Structure

```text
bakery-agent/
├── main.py
├── graph.py
├── tools.py
├── .env
├── requirements.txt
└── data/
    └── orders.csv
```

## Technologies
- Python
- LangChain
- LangGraph
- Groq LLM
- Pydantic
- CSV

## Setup

1. Install dependencies:

```bash
pip install langgraph langchain-groq langchain-core pydantic python-dotenv
```

2. Add your Groq API key to `.env`:

```env
GROQ_API_KEY=your_groq_api_key
```

3. Run the application:

```bash
python main.py
```

## Workflow

1. Customer enters a cake order.
2. AI extracts the order details.
3. The owner reviews the order.
4. LangGraph pauses until approval is received.
5. If approved, the order is saved to `data/orders.csv`.
6. If rejected, the customer receives a rejection message.

## Purpose

This project demonstrates structured output, AI agents, graph workflows, human-in-the-loop approval, and state management using LangGraph.</WritingBlock
