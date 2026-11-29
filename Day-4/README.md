

# Day 4 – Tools, Structured Output and Google Sheets

## Project: Sweet Crumbs Home Bakery AI Agent

### Overview
This project builds an AI-powered bakery assistant using LangChain, Groq, and Google Sheets. The agent helps customers check cake prices, view bakery opening hours, and place orders. It uses tools to perform actions and Google Sheets to store order details.

### Technologies Used
- Python
- LangChain
- LangGraph
- Groq API
- Pydantic
- Google Colab
- Google Sheets
- gspread

### Bakery Information

**Menu and Prices**

| Item | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

**Opening Hours**

- Monday–Saturday: 9 AM – 8 PM
- Sunday: 10 AM – 6 PM

**Additional Information**
- Orders require at least 24 hours' notice.
- Eggless versions are available for all cakes.
- Delivery availability is not guaranteed.
- Unknown information should be confirmed with the bakery owner.

### Features
1. **Price Checking:** Checks the price of bakery products and calculates the total cost.
2. **Opening Hours:** Provides bakery opening hours for a requested day.
3. **Order Management:** Collects and validates customer order details.
4. **Google Sheets Integration:** Automatically stores valid orders in Google Sheets.
5. **Structured Output:** Uses Pydantic models to extract structured order information from customer messages.
6. **Conversation Memory:** Maintains conversation history during the session.
7. **Tool Calling:** Uses LangChain tools to perform bakery-related operations.

### Tools Created
- `get_price()` – Checks product prices and calculates totals.
- `is_open()` – Checks bakery opening hours.
- `log_order()` – Validates and saves customer orders to Google Sheets.
- `bakery_price_lookup()` – Custom price lookup tool.
- `bakery_availability_check()` – Custom availability checking tool.
- `log_sweet_crumbs_order()` – Saves structured orders to a separate Google Sheet.

### Order Details
Each order contains:
- Customer name
- Item
- Quantity
- Required date
- Eggless preference
- Total amount

### Setup Instructions

1. Open the assignment notebook in Google Colab.
2. Install the required Python packages.
3. Add your `GROQ_API_KEY` to Colab Secrets.
4. Authenticate your Google account.
5. Run the notebook cells in order.
6. Allow Google Sheets access when prompted.
7. Test the AI agent using customer messages.
8. Verify that valid orders are saved in Google Sheets.

### Example Customer Messages

```text
1. What is the price of a chocolate cake?

2. I'm Ravi. Please book 2 eggless chocolate cakes
   for 24 December.

3. Is the bakery open on Sunday?

4. Can I order a donut?

5. I want to order 3 cupcakes.

6. I need one plum cake. What is the total price?
```

### Testing
The project includes tests for:
- Product price checking.
- Bakery opening hours.
- Valid order creation.
- Invalid menu items.
- Missing order information.
- Zero or invalid quantities.
- Structured extraction from customer messages.
- Google Sheets order logging.
- Tool descriptions and tool-calling traces.

### Learning Outcomes
Through this project, I learned:
- How to create tools using LangChain.
- How AI agents call external tools.
- How to use Pydantic for structured data validation.
- How to connect Google Sheets with Python.
- How to save customer orders automatically.
- How to inspect agent execution using `pretty_print()`.
- How tool descriptions influence an AI agent's behavior.

### Conclusion
The Sweet Crumbs Home Bakery AI Agent demonstrates how AI agents can interact with external tools, validate structured information, and save data in Google Sheets. It provides a foundation for building practical AI-powered business assistants.

