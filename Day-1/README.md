# Day 1 Build: LLM Basics and First API Call

This project contains the Day 1 exercises for learning how to work with a Large Language Model (LLM) through the Groq API.

It includes a customer-support chatbot for **Sweet Crumbs Home Bakery**, experiments with temperature, tests hallucination and conversation memory, compares English and Telugu token usage, and builds a chatbot for **Smart Stationery Store**.

## 1. Project Tasks

1. **Main build – Sweet Crumbs Home Bakery**
   - Create a system prompt using the bakery's facts and rules.
   - Ask: `Can I get an eggless cake today evening?`
   - Print the assistant's answer and token usage.

2. **Temperature experiment**
   - Ask the model to write a tagline three times with temperature `0.2`.
   - Repeat three times with temperature `1.2`.
   - Compare the responses.

3. **Hallucination test**
   - Remove the bakery facts from the system prompt.
   - Ask: `Do you deliver to Kakinada?`
   - Check whether the assistant uses the fallback instruction instead of inventing information.

4. **No-memory experiment**
   - Send `My name is Ravi` in one API call.
   - Ask `What is my name?` in a separate API call.
   - Then send both messages in the same conversation history and compare the result.

5. **Token comparison**
   - Ask the same question in English and Telugu.
   - Compare `response.usage.prompt_tokens`.

6. **Your business – Smart Stationery Store**
   - Create a system prompt with the store facts and rules.
   - Test it with three customer questions.

## 2. Business Information

### Sweet Crumbs Home Bakery

**Facts**
- Cakes are baked only after receiving orders.
- Orders require 24 hours' notice.
- All cakes have eggless versions.
- Plum cake: Rs 500.
- Chocolate cake: Rs 650.
- Cupcake: Rs 80.

**Rules**
- Never promise a delivery time.
- If the answer is not included in the facts, reply: `I'll check with the owner.`
- Keep answers under 50 words.
- Be friendly.
- Reply in English or Telugu according to the customer's language.

### Smart Stationery Store

**Facts**
- Notebook: Rs 50.
- Pen: Rs 10.
- Pencil: Rs 5.
- School bag: Rs 500.
- Shop hours: 9 AM to 8 PM.

**Rules**
- Always be friendly.
- Do not provide information outside the supplied facts.
- Keep answers under 50 words.

## 3. Requirements

- Python 3
- Google Colab or another Python environment
- A Groq API key
- Internet connection

## 4. Setup

### Step 1: Install packages

In Google Colab, run:

```python
!pip install groq openai
```

### Step 2: Configure your API key

In Google Colab:
1. Open the **Secrets** panel (key icon).
2. Add a secret named `GROQ_API_KEY`.
3. Paste your Groq API key.
4. Enable notebook access for the secret.

### Step 3: Connect to Groq

```python
from google.colab import userdata
from openai import OpenAI

client = OpenAI(
    api_key=userdata.get("GROQ_API_KEY"),
    base_url="https://api.groq.com/openai/v1"
)

MODEL = "openai/gpt-oss-20b"

print("Groq API connected successfully!")
```

If you are not using Google Colab, configure the key as an environment variable and read it securely. Do not publish your API key or commit it to GitHub.

## 5. Run the Exercises

Run the code snippets in this order:

1. API setup
2. Sweet Crumbs main build
3. Temperature experiment
4. Hallucination test
5. No-memory experiment
6. English and Telugu token comparison
7. Smart Stationery Store chatbot

Each exercise sends an API request and prints the model's response. The token comparison also prints prompt-token usage.

## 6. Expected Learning Outcomes

After completing the exercises, you should be able to:

- Explain how a system prompt guides an LLM's responses.
- Make a chat-completion API request.
- Understand how temperature can affect response variation.
- Test whether an assistant invents information when facts are missing.
- Understand that separate API calls do not automatically share conversation history.
- Pass earlier messages to provide conversation context.
- Read prompt-token usage from an API response.
- Build a simple business customer-support assistant using supplied facts and rules.

## 7. Important Notes

- Model responses can vary between runs.
- Token counts can vary depending on the model and exact prompt.
- The assistant should not invent business information that is not included in its system prompt.
- The stationery-store questions are test examples; the store facts above are the only facts the assistant should rely on.
- Keep your API key private. Never put it in a public source file or repository.

## 8. Completion Checklist

- [ ] Groq API connection works.
- [ ] Sweet Crumbs main build runs successfully.
- [ ] Temperature 0.2 and 1.2 outputs are compared.
- [ ] Hallucination test is completed.
- [ ] Separate-call and conversation-history memory tests are compared.
- [ ] English and Telugu prompt-token counts are compared.
- [ ] Smart Stationery Store chatbot answers all three test questions.

---


**Project:** Day 1 – LLM Basics and First API Call  
**API provider:** Groq  
**Model:** `openai/gpt-oss-20b`
