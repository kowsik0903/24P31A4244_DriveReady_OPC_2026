# Day 6 – Workflows, Planning and LangGraph

## Project Overview

This project demonstrates how to build AI-powered workflows using Python, LangChain, LangGraph, Groq, and ChromaDB.

The project uses the *Sweet Crumbs Home Bakery* case study. It classifies customer messages and routes them to different AI agents based on their intent.

The workflow handles cake orders, customer FAQs, pricing questions, and general messages.

## Technologies Used

- Python
- Google Colab
- LangChain
- LangGraph
- Groq LLM
- ChromaDB
- Pydantic
- TypedDict

## Features

- *Groq API Integration:* Connects to a Groq language model.
- *Bakery Tools:* Provides cake prices, opening hours, and order booking.
- *ChromaDB Knowledge Base:* Stores bakery FAQs and policies.
- *RAG Search:* Retrieves relevant information from the FAQ knowledge base.
- *Intent Classification:* Classifies messages into order, FAQ, and other categories.
- *Two Focused Agents:* Uses separate FAQ and order agents.
- *Conditional Routing:* Routes customer messages to the appropriate agent.
- *Graph Visualization:* Displays the LangGraph workflow.
- *Workflow Streaming:* Shows graph execution updates.

## Bakery Menu

| Item | Price |
|---|---:|
| Cupcake | ₹80 |
| Chocolate Cake | ₹650 |

## Project Tasks

### TASK 1: Create State and Intent Classifier

- Define BakeryState using TypedDict.
- Create an Intent model using Pydantic.
- Define three intent categories:
  - order
  - faq
  - other
- Use structured output to classify customer messages.

### TASK 2: Create Two Focused Agents

- Create an FAQ agent for customer questions.
- Create an order agent for bakery orders.
- Integrate tools such as search_faq, get_price, is_open, and log_order.
- Give each agent a specific system prompt and responsibility.

### TASK 3: Create Nodes, Edges and Compile Graph

- Create workflow nodes:
  - classify
  - answer_faq
  - take_order
  - other
- Connect nodes using StateGraph.
- Implement conditional routing.
- Compile the workflow using builder.compile().

### TASK 4: Visualize the LangGraph Workflow

- Generate the graph using Mermaid.
- Display the workflow diagram in Google Colab.
- Understand the connections between nodes and conditional edges.

### TASK 5: Run and Watch Workflow Execution

- Test different customer messages.
- Route messages to the correct agents.
- Stream graph execution using graph.stream().
- Display the detected intent and generated response.

## Project Workflow

text
          Customer Message
                 |
                 v
          Intent Classifier
                 |
          Conditional Router
           /      |      \
          /       |       \
       Order     FAQ      Other
         |        |         |
     Order     FAQ Agent  Fixed Reply
     Agent       |         |
         |        |         |
         v        v         v
                END


## Installation

Install the required libraries in Google Colab:

python
!pip install -q -U langchain langchain-groq langgraph chromadb pydantic typing_extensions


## Groq API Configuration

Create a Groq API key and configure it securely:

python
import os
import getpass

os.environ["GROQ_API_KEY"] = getpass.getpass(
    "Enter your Groq API Key: "
)


## How to Run

1. Open the project notebook in Google Colab.
2. Install the required libraries.
3. Import the required packages.
4. Connect the Groq API.
5. Create bakery tools.
6. Create the ChromaDB FAQ knowledge base.
7. Create the FAQ search tool.
8. Execute Tasks 1–5 in order.
9. Visualize the graph and test different customer messages.

## Expected Outcome

A working AI-powered bakery workflow that:

- Understands customer messages.
- Classifies customer intent.
- Routes messages to the correct agent.
- Answers bakery FAQs using RAG.
- Calculates cake prices.
- Collects and records customer orders.
- Visualizes and streams workflow execution.

## Limitations

- Order records are stored in a temporary Python list.
- ChromaDB uses an in-memory client in this implementation.
- Data may be lost when the Google Colab runtime restarts.
- The workflow does not include persistent conversation memory.

---

*Project:* Day 6 – Workflows, Planning and LangGraph  
*Case Study:* Sweet Crumbs Home Bakery  
*Platform:* Google Colab  
*Status:* Implementation and Testing
