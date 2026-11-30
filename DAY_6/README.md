# AI Assistant Development Using Python, LangChain and LangGraph

## 1. Project Overview

This project focuses on learning and implementing AI-powered applications using Python, Large Language Models (LLMs), LangChain, and LangGraph.

It covers the development of conversational AI assistants, tool integration, structured outputs, retrieval-augmented generation (RAG), and workflow automation.

The project includes a bakery assistant for Sweet Crumbs Home Bakery and a tool-enabled AI chatbot that can retrieve information using external tools.

## 2. Objectives

- Understand how Large Language Models work with Python.
- Connect Groq models using API integration.
- Build conversational AI applications.
- Understand LangChain prompts, chains, and message history.
- Create AI agents that can use external tools.
- Implement workflows using LangGraph.
- Store and retrieve information using ChromaDB.
- Understand structured outputs and intent classification.
- Explore Reinforcement Learning from Human Feedback (RLHF).

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development environment |
| Groq API | Access to LLMs |
| LangChain | Building LLM applications |
| LangGraph | Creating state-based AI workflows |
| ChromaDB | Vector storage and semantic search |
| Pydantic | Structured data validation |
| Google Sheets | Storing customer orders |
| Wikipedia | External information retrieval |
| arXiv | Research paper retrieval |
| Sentence Transformers | Generating text embeddings |

## 4. Implementation

### Day 1 – Introduction to Groq and LLMs

- Installed and configured LangChain Groq.
- Connected to the Groq API.
- Initialized the ChatGroq model.
- Created a basic chatbot using system and human messages.
- Explored prompt instructions and model responses.
- Introduced prompt-guard concepts.

### Day 2 – Working with the OpenAI-Compatible API

- Connected to Groq using the OpenAI Python client.
- Configured the API key and Groq base URL.
- Generated responses using chat completions.
- Created a bakery assistant system prompt.
- Practiced Python dictionaries and JSON.
- Created functions for calculating product prices.
- Implemented conversation history and error handling.

### Day 3 – LangChain and Prompt Templates

- Installed LangChain and LangChain-Groq.
- Initialized the language model.
- Used `ChatPromptTemplate` to create reusable prompts.
- Used `MessagesPlaceholder` to maintain conversation history.
- Used `StrOutputParser` to extract text responses.
- Created an LLM chain using the pipe operator.
- Implemented basic response testing.

### Day 4 – AI Agents and Tool Integration

Developed an AI-powered bakery assistant with tools.

Main features:

- Retrieve product prices using `get_price`.
- Check bakery opening hours using `is_open`.
- Save customer orders using `log_order`.
- Validate order information using Pydantic.
- Store orders in Google Sheets.
- Maintain conversation history.

The assistant uses tools to perform specific operations instead of relying only on generated responses.

### Day 5 – RAG and ChromaDB

Implemented a basic Retrieval-Augmented Generation approach for bakery FAQs.

Main steps:

1. Created a collection of frequently asked questions.
2. Stored bakery policies and information as documents.
3. Used ChromaDB to store and retrieve information.
4. Created a `search_faq` tool.
5. Connected FAQ retrieval with the AI agent.
6. Used retrieved information to answer customer policy questions.

Example FAQ topics:

- Delivery policies.
- Payment methods.
- Cancellation policies.
- Eggless cakes.
- Allergens.
- Cake storage.
- Pickup timings.
- Discounts.

### Day 6 – Intent Classification and LangGraph

Explored structured output and workflow-based chatbot development.

Implemented:

- Intent classification using Pydantic.
- Three intent categories: `order`, `faq`, and `other`.
- State management using `TypedDict`.
- Workflow creation using `StateGraph`.
- Conditional routing based on customer intent.
- Separate nodes for handling orders, FAQs, and other messages.

The workflow directs customer messages to the appropriate processing function.

### Working with External Tools

Created a LangGraph chatbot that integrates external information retrieval tools.

Tools implemented:

- **Wikipedia Tool:** Retrieves information from Wikipedia.
- **arXiv Tool:** Searches academic research papers.

The chatbot uses:

- `StateGraph` to define the workflow.
- `ToolNode` to execute tools.
- `tools_condition` to determine whether a tool should be called.
- `ChatGroq` as the language model.
- Message state management to maintain conversation context.

### Understanding RLHF

Studied Reinforcement Learning from Human Feedback.

Topics covered:

- Human feedback collection.
- Reward models.
- Reinforcement learning.
- Proximal Policy Optimization (PPO).
- KL regularization.
- Model alignment and safety.
- Advantages and challenges of RLHF.

## 5. Key Concepts Learned

| Concept | Description |
|---|---|
| LLM | Generates responses from user prompts |
| Prompt Engineering | Guides model behaviour using instructions |
| LangChain | Connects models, prompts, tools, and chains |
| LangGraph | Builds structured AI workflows |
| AI Agent | Uses tools to perform tasks |
| Tool Calling | Allows an LLM to invoke external functions |
| Embeddings | Represents text as numerical vectors |
| RAG | Retrieves relevant information before generating answers |
| ChromaDB | Stores and searches vector-based information |
| Pydantic | Validates structured data |
| RLHF | Uses human feedback to improve model behaviour |

## 6. Expected Outcomes

After completing the exercises, the project demonstrates the ability to:

- Build conversational AI applications.
- Connect Python applications to Groq models.
- Create reusable LangChain chains.
- Develop AI agents with custom tools.
- Store customer orders in Google Sheets.
- Retrieve relevant information from ChromaDB.
- Build conditional workflows using LangGraph.
- Integrate external tools such as Wikipedia and arXiv.
- Understand the fundamentals of RAG and RLHF.

## 7. Conclusion

This project provides practical experience in developing AI-powered applications using Python and modern LLM frameworks.

It progresses from basic API integration to conversational assistants, tool-enabled agents, vector-based retrieval, and graph-based workflows.

These exercises build a foundation for developing more advanced AI agents and intelligent applications.
