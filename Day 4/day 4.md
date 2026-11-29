# AI Agent – Sweet Crumbs Home Bakery

## Overview

This project implements an intelligent AI-powered bakery order assistant using LangChain, the Groq API, and Google Sheets integration. The AI agent interacts with customers, answers queries about product prices and opening hours, collects order details, and automatically saves orders to Google Sheets.

The project demonstrates Agentic AI concepts such as tool calling, structured data validation, conversational memory, and real-world task automation.

## Features

- AI-powered customer support assistant.
- Automatic product price calculation.
- Bakery opening hours inquiry.
- Customer order collection and validation.
- Automatic order storage in Google Sheets.
- Conversational memory for context-aware responses.
- English and Telugu language support.
- Eggless cake ordering support.
- Error handling and retry mechanism.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | AI agent development and tool calling |
| Groq API | Large language model integration |
| GPT-OSS-20B | Language model for generating responses |
| Pydantic | Structured data validation |
| Google Sheets | Order storage |
| `gspread` | Google Sheets integration |
| Google Colab | Development and execution environment |

## System Workflow

1. The customer enters a message.
2. The AI agent understands the customer's request.
3. The agent selects the appropriate tool.
4. The selected tool performs the required operation.
5. Order details are validated using Pydantic when an order is placed.
6. Valid orders are stored in Google Sheets.
7. The agent generates a customer-friendly response.
8. Conversation history is maintained for future interactions.

## Available AI Agent Tools

| Tool | Description |
|---|---|
| `get_price()` | Calculates the total price based on item and quantity. |
| `is_open()` | Retrieves bakery opening hours for a specified day. |
| `log_order()` | Validates and saves customer orders to Google Sheets. |

## Bakery Menu

| Product | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

## Business Rules

- Orders require 24 hours' advance notice.
- All cakes have eggless versions.
- Customer name, item, quantity, and pickup date are required to place an order.
- Prices and opening hours are retrieved using dedicated tools.
- Responses are friendly and limited to under 60 words, as instructed in the system prompt.

## Opening Hours

| Days | Timings |
|---|---|
| Monday – Saturday | 9 AM – 8 PM |
| Sunday | 10 AM – 6 PM |

## Installation and Setup

### Step 1: Open the Notebook

Open `AI_Agent.ipynb` in Google Colab.

### Step 2: Install Dependencies

```bash
pip install langchain langchain-groq gspread
```

### Step 3: Configure Groq API

1. Visit the [Groq Console](https://console.groq.com/).
2. Create a Groq API key.
3. Open the **Secrets** section in Google Colab.
4. Add a secret named `GROQ_API_KEY`.
5. Enable notebook access to the secret.

### Step 4: Authenticate Google Account

Run the Google authentication cell and grant the required permissions to access Google Sheets.

### Step 5: Create the Orders Sheet

The notebook creates a Google Sheet named `Sweet Crumbs Orders` with the following columns:

- Name
- Item
- Quantity
- Pickup Date
- Eggless
- Total Price

> **Note:** Create the sheet only once. For subsequent executions, open the existing sheet to avoid creating duplicate spreadsheets.

### Step 6: Run the AI Agent

Execute the notebook cells sequentially and interact with the agent using the `chat()` function.

## Example Interactions

### Price and Opening Hours Inquiry

**Customer:**
> Are you open on Sunday? How much are 2 chocolate cakes?

**Expected Agent Response:**
> Yes! We are open on Sunday from 10 AM to 6 PM. Two chocolate cakes cost ₹1,300.

### Placing an Order

**Customer:**
> I'm Ravi. Please book 2 eggless chocolate cakes for 24 Dec.

**Expected Agent Response:**
> Your order for 2 eggless chocolate cakes for 24 Dec has been saved. The total amount is ₹1,300.

## Google Sheets Order Storage

An example of a successfully saved order:

| Name | Item | Qty | Date | Eggless | Total |
|---|---|---:|---|---|---:|
| Ravi | Chocolate Cake | 2 | 24 Dec | Yes | 1300 |

## Agentic AI Concepts Implemented

- Large Language Model integration
- Tool calling
- System prompting
- AI agent decision-making
- Structured output validation
- Conversational memory
- External API integration
- Business process automation
- Exception handling

## Project Structure

```text
AI-Agent/
├── AI_Agent.ipynb
└── README.md
```

## Current Limitations

- Conversation history is stored temporarily during notebook execution.
- The 24-hour advance notice rule is prompt-based and is not programmatically validated.
- Pickup dates are stored as customer-provided text.
- An active internet connection and valid API credentials are required.

## Future Enhancements

- Web-based chatbot interface using Streamlit.
- WhatsApp chatbot integration.
- Online payment integration.
- Persistent conversational memory.
- Automatic pickup date and time validation.
- Order cancellation and modification.
- Email and SMS order confirmations.
- Bakery inventory management.
- Sales analytics dashboard.

## Learning Outcomes

Through this project, I gained practical knowledge of building AI agents, integrating external tools, maintaining conversational context, validating structured data, and automating real-world business operations using Agentic AI.

## Conclusion

The Sweet Crumbs AI Agent demonstrates how Agentic AI can automate customer support and order management for small businesses. By combining language models, intelligent tool calling, and Google Sheets integration, the system provides an interactive and efficient bakery order management solution.