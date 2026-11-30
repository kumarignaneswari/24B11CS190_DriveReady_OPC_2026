# 🏡 Real Estate Chatbot Using LangGraph

## 📌 Project Overview

This project is a Real Estate AI Chatbot developed using **Python, LangChain, LangGraph, and Groq LLM**.

The chatbot helps customers with property enquiries, property details, frequently asked questions (FAQs), and site visit enquiries.

It uses LangGraph to create a structured workflow that identifies customer intent and routes questions to the appropriate node.

## 🚀 Technologies Used

- Python
- LangChain
- LangGraph
- Groq API
- Pydantic
- Google Colab

## ✨ Features

- **Property Enquiries:** Retrieve property information using property IDs.
- **FAQ Handling:** Answer questions about home loans, property documents, registration and policies.
- **Site Visit Enquiries:** Collect customer details and record site visit enquiries.
- **Intent Classification:** Identify whether a customer needs property information, FAQ support or general assistance.
- **Conditional Routing:** Direct customer questions to the appropriate LangGraph node.
- **Graph Visualization:** Visualize the workflow using LangGraph.

## 🏠 Sample Property Data

| Property ID | Property Name | Location | Price | Bedrooms | Availability |
|---|---|---|---|---|---|
| P101 | Green Valley Apartment | Hyderabad | ₹65 Lakhs | 2 | Available |
| P102 | Sunshine Villa | Vijayawada | ₹90 Lakhs | 3 | Available |

## 🔄 LangGraph Workflow

The chatbot follows this workflow:

```text
             START
               |
               v
            CLASSIFY
               |
       +-------+--------+
       |       |        |
       v       v        v
      FAQ   PROPERTY   OTHER
             ENQUIRY
       |       |        |
       v       v        v
      END     END      END
```

### Workflow Components

1. **State:** Maintains customer messages, intent and chatbot replies.
2. **Nodes:** Perform classification, FAQ handling and property enquiry tasks.
3. **Edges:** Connect the different nodes.
4. **Conditional Edges:** Route questions based on customer intent.
5. **Tools:** Retrieve property details, search FAQs and record enquiries.

## 💬 Sample Interactions

**Customer:** Show me the details of property P101.

**Chatbot:** 
- Property: Green Valley Apartment
- Location: Hyderabad
