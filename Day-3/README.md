# Day 3 – Your First Agent: What an Agent Is and LangChain

## Project Name
**Sweet Crumbs Home Bakery – AI Customer Support Chatbot**

## Project Description
This project develops an AI-powered customer support chatbot for Sweet Crumbs Home Bakery using Python, LangChain, and the Groq API.

The chatbot answers customer questions about cake prices, eggless cakes, availability, and bakery services. It follows predefined business rules and uses an LLM to generate helpful responses.

## Technologies Used
- Python
- Google Colab
- LangChain
- LangChain-Groq
- Groq API
- Pandas
- CSV

## Business Information

**Business Name:** Sweet Crumbs Home Bakery

| Product | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 each |

### Business Rules
- Orders require at least 24 hours' notice.
- All cakes are available in eggless versions.
- Do not promise delivery.
- For unknown information, respond: "I'll check with the owner."

## Project Tasks

### Task 1: Customize the SYSTEM Prompt
Created a SYSTEM prompt for Sweet Crumbs Home Bakery that defines the chatbot's role, business information, pricing, and customer support rules.

### Task 2: Create Customer Test Cases
Created a `tests.csv` file containing 10 customer questions and expected keywords.

The test cases cover:
- Product prices
- Eggless cake availability
- Same-day cake orders
- Delivery questions
- Multiple product quantities
- Unknown products

### Task 3: Run Tests and Improve the Prompt
Executed the chatbot against all 10 test cases.

Improved the SYSTEM prompt to make responses more accurate and consistent.

Recorded the test results before and after improving the prompt.

### Task 4: Experiment with Temperature
Changed the LLM temperature from `0.3` to `1.0`.

Ran the tests twice to observe differences in chatbot responses.

### Task 5: Identify Different Types of Jobs

| Job | Category |
|---|---|
| Calculate cake prices | Plain Code |
| Answer questions about eggless cakes | One LLM Call |
| Receive an order, check availability, and record it | Agent |

### Task 6: Create Python Functions
Created two Python functions using type hints and docstrings.

**1. Price Lookup**
`get_price(item: str, qty: int = 1) -> int`

Calculates the total price of a selected bakery product.

**2. Availability Check**
`is_available(item: str) -> bool`

Checks whether a product is available in the bakery menu.

### Task 7: Agent Preview
Created an agent preview using LangChain's `create_agent()`.

The preview uses the chatbot's SYSTEM prompt. It currently has no tools connected.

## Project Files

```text
Day3_Sweet_Crumbs_Assignment/
│
├── Day3_Sweet_Crumbs_Assignment.ipynb
├── tests.csv
└── README.md
```

## Installation

Install the required packages in Google Colab:

```python
!pip install -U langchain langchain-core langchain-groq langgraph
```

If you encounter an import error after installation, restart the Colab runtime and execute the notebook cells again from the beginning.

## API Configuration

1. Create a Groq API key.
2. Open Google Colab.
3. Go to Secrets (key icon).
4. Add a secret named `GROQ_API_KEY`.
5. Enable notebook access to the secret.

Example:

```python
import os
from google.colab import userdata

os.environ["GROQ_API_KEY"] = userdata.get("GROQ_API_KEY")
```

## How to Run

1. Open the notebook in Google Colab.
2. Install the required packages.
3. Configure the Groq API key.
4. Run the notebook cells in order.
5. Create and execute the 10 customer test cases.
6. Improve the SYSTEM prompt and rerun the tests.
7. Experiment with temperature `1.0`.
8. Execute the Python functions.
9. Run the agent preview.

## Expected Learning Outcomes

- Understand the basics of LLMs and AI agents.
- Learn how to create a chatbot using LangChain.
- Understand SYSTEM prompts and temperature settings.
- Create and execute automated chatbot tests.
- Understand the difference between plain code, LLM calls, and agents.
- Write Python functions with type hints and docstrings.
- Understand the basic structure of a LangChain agent.

## Conclusion

This project demonstrates how to build a basic AI customer support chatbot for a home bakery using LangChain and Groq.

It provides practical experience with prompt engineering, automated testing, LLM temperature settings, Python functions, and the introduction to AI agents.

**Note:** Update the test pass rates and observations in your project report using the actual results from your notebook.
