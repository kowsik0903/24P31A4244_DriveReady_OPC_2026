# Day 2 – Prompts, Memory and Python Agents

## Project: Sweet Crumbs Home Bakery Chatbot

### About the Project
This project develops a simple AI-powered chatbot for Sweet Crumbs Home Bakery using Python and the Groq API.

The chatbot helps customers learn about bakery products, check prices, ask about eggless cakes, and place order enquiries. It uses system prompts, conversation memory, Python functions, decorators, and error handling.

## Technologies Used
- Python
- Google Colab
- Groq API
- OpenAI Python SDK
- JSON

## Bakery Menu

| Item | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

## Tasks Completed

1. **Messages and Roles** – Understanding system, user, and assistant messages.
2. **System Prompt** – Defining the chatbot's role, facts, rules, and response format.
3. **Few-Shot Examples** – Using examples to guide chatbot responses.
4. **JSON Order Extraction** – Extracting order information in JSON format.
5. **Conversation Memory** – Maintaining previous conversation messages.
6. **Python Dictionaries and JSON** – Storing and handling bakery menu information.
7. **Functions and Type Hints** – Creating reusable Python functions.
8. **Decorators** – Logging function calls using a custom decorator.
9. **Error Handling** – Handling API errors using try/except.

## Final Project Features

- Friendly bakery chatbot.
- English and Telugu responses.
- Bakery menu and price information.
- Eggless cake information.
- Order enquiries.
- Customer conversation memory.
- Automatic price calculation.
- API error handling.

## API Setup

Install the required packages:

```python
!pip install -q groq openai
```

Configure the Groq API using Google Colab Secrets:

```python
import os
from google.colab import userdata
from openai import OpenAI

os.environ["GROQ_API_KEY"] = userdata.get("GROQ_API_KEY")

client = OpenAI(
    api_key=os.environ["GROQ_API_KEY"],
    base_url="https://api.groq.com/openai/v1"
)

MODEL = "openai/gpt-oss-20b"
```

**Note:** Add your Groq API key as a Colab Secret named `GROQ_API_KEY`. Never share your API key publicly.

## How to Run

1. Open the Day 2 notebook in Google Colab.
2. Install the required Python packages.
3. Configure the Groq API key.
4. Execute Tasks 1–9 in order.
5. Run the final combined chatbot code.
6. Enter questions in the chatbot input.
7. Type `exit` to stop the chatbot.

## Sample Output

```text
[log] get_price('cupcake', 6) -> 480
Total for 6 cupcakes: 480

You: What is the price of a chocolate cake?

Bot: A chocolate cake costs ₹650.
```

## Learning Outcomes

- Learned how system prompts control AI behaviour.
- Understood conversation memory.
- Practised Python dictionaries and JSON.
- Created functions with type hints.
- Implemented decorators.
- Learned API error handling.
- Built an interactive AI chatbot using Groq.

## Conclusion

Successfully completed Day 2 by combining prompt engineering, memory, Python programming, and API integration to build an interactive Sweet Crumbs Home Bakery chatbot.
