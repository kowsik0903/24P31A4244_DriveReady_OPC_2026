# Day 5 – Memory and RAG: An AI Agent That Remembers and Looks Things Up

## Project: Laptop Repair Assistant

### 1. Objective

The objective of Day 5 is to upgrade the Day-4 Laptop Repair Assistant by adding:

- Retrieval-Augmented Generation (RAG).
- ChromaDB vector database.
- FAQ knowledge retrieval.
- Conversation memory.
- Multiple customer conversation threads.

The agent can retrieve business information from its knowledge base and remember customer details within the same conversation.

### 2. Technologies Used

- Python
- LangChain
- LangGraph
- Groq LLM
- ChromaDB
- Pydantic
- Jupyter Notebook / Google Colab

### 3. Day-4 Project Integration

The existing Laptop Repair Assistant tools are reused:

| Tool | Purpose |
|---|---|
| `get_repair_cost()` | Calculates repair costs |
| `check_repair_slot()` | Checks technician availability |
| `log_repair_booking()` | Saves confirmed bookings |

### 4. Task 1 – Create a Knowledge Base

Created a FAQ knowledge base containing laptop repair business information.

The knowledge base includes:
- Available repair services.
- Repair pricing information.
- Technician working hours.
- Business-related information.

### 5. Task 2 – Store FAQs in ChromaDB

Used ChromaDB to store and retrieve business information.

```python
import chromadb

client = chromadb.Client()

faq = client.get_or_create_collection(
    name="laptop_repair_knowledge"
)

faq.upsert(
    ids=list(FAQS.keys()),
    documents=list(FAQS.values())
)
```

### 6. Task 3 – Create the RAG Search Tool

Created a `search_faq()` tool to retrieve the three most relevant FAQ documents.

```python
@tool
def search_faq(question: str) -> str:
    """Search laptop repair business FAQs."""

    results = faq.query(
        query_texts=[question],
        n_results=3
    )

    documents = results["documents"][0]

    return "\n".join(documents)
```

### 7. Task 4 – Add Conversation Memory

Integrated LangGraph's `InMemorySaver` to maintain conversation history.

```python
from langgraph.checkpoint.memory import InMemorySaver

memory = InMemorySaver()
```

This allows the agent to remember customer information within the same conversation thread.

### 8. Task 5 – Create the Day-5 Agent

Integrated the Day-4 business tools and the new RAG search tool into one AI agent.

```python
agent = create_agent(
    model=llm,
    tools=[
        get_repair_cost,
        check_repair_slot,
        log_repair_booking,
        search_faq
    ],
    system_prompt=SYSTEM,
    checkpointer=InMemorySaver()
)
```

### 9. Task 6 – Implement the Chat Function

Created a chat function that uses a unique thread ID for each customer.

```python
def chat(thread_id: str, text: str) -> str:

    config = {
        "configurable": {
            "thread_id": thread_id
        }
    }

    result = agent.invoke(
        {
            "messages": [
                {"role": "user", "content": text}
            ]
        },
        config
    )

    return result["messages"][-1].content
```

### 10. Task 7 – Test Multiple Conversations

Tested the agent with different customer thread IDs.

```python
print(chat("ravi", "My name is Ravi."))
print(chat("ravi", "What is my name?"))

print(chat("sravani", "My name is Sravani."))
print(chat("sravani", "What is my name?"))
```

Each thread maintains its own conversation history.

### 11. Task 8 – Test the Agent

Tested the following scenarios:

1. Available laptop repair services.
2. Screen replacement cost.
3. Battery replacement cost.
4. Cost calculation for multiple devices.
5. Technician availability on weekdays.
6. Saturday working hours.
7. Sunday shop availability.
8. FAQ retrieval using RAG.
9. Remembering customer names.
10. Maintaining separate customer conversations.
11. Collecting booking details.
12. Asking for confirmation before saving a booking.

### 12. Task 9 – Expected Results

- The agent retrieves relevant information from ChromaDB.
- The agent uses the correct tools for repair costs and technician availability.
- The agent remembers customer details within the same thread.
- Different customers have separate conversation histories.
- The agent saves a booking only after customer confirmation.

### 13. Learning Outcomes

Through this task, I learned:

- How Retrieval-Augmented Generation works.
- How to create and use a ChromaDB collection.
- How to retrieve relevant documents using similarity search.
- How to integrate custom tools with an AI agent.
- How to implement conversation memory using LangGraph.
- How to manage multiple conversations using thread IDs.
- How to upgrade an existing AI agent with RAG and memory.

### 14. Conclusion

Successfully upgraded the Day-4 Laptop Repair Assistant into a Day-5 AI agent with Memory and RAG.

The agent can now look up business information from ChromaDB, use repair-related tools, remember customer conversations, and manage confirmed repair bookings.

**Day 5 Task Completed – Memory and RAG.**
