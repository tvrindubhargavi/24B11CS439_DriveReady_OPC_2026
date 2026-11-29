# Agentic AI – Day 1 to Day 6

## Overview

This project demonstrates the step-by-step development of an intelligent AI-powered customer support and order management assistant for **Sweet Crumbs Home Bakery**.

The project covers fundamental Large Language Model concepts, prompt engineering, conversational memory, LangChain, tool calling, Retrieval-Augmented Generation (RAG), structured output, and LangGraph-based multi-agent workflows.

The notebook progressively develops a basic chatbot into an intelligent AI system capable of classifying customer intentions, retrieving business policies, calculating prices, and storing customer orders in Google Sheets.

## Features

* AI-powered customer support chatbot.

* Groq API integration.

* Prompt engineering and system instructions.

* Prompt injection detection using Prompt Guard.

* Conversational memory.

* English and Telugu response instructions.

* Automated product price calculation.

* Structured data validation using Pydantic.

* Automated order storage in Google Sheets.

* RAG-based FAQ retrieval using ChromaDB.

* Independent conversation threads.

* Customer intent classification.

* Specialized FAQ and order agents.

* Conditional routing using LangGraph.

* Workflow visualization and execution streaming.

* Automated response testing using CSV files.

## Technologies Used

| Technology | Purpose | 
| ----- | ----- | 
| Python | Core programming language | 
| Groq API | Large Language Model integration | 
| GPT-OSS-120B | Text generation and intent classification | 
| GPT-OSS-20B | Tool-based AI agent | 
| Llama Prompt Guard | Prompt injection detection demonstration | 
| OpenAI SDK | Communication with Groq's compatible API | 
| LangChain | Prompt templates, chains, and AI agents | 
| LangGraph | Stateful workflows and conditional routing | 
| Pydantic | Structured output and data validation | 
| ChromaDB | Vector storage and semantic retrieval | 
| Google Sheets | Customer order storage | 
| Gspread | Google Sheets integration | 
| Google Colab | Development and execution environment | 

## Day-Wise Implementation

### Day 1 – Introduction to LLMs and Prompt Engineering

Introduces the fundamentals of interacting with Large Language Models and designing system prompts.

**Concepts covered:**

* Large Language Model interaction.

* System and human messages.

* Role-based prompting.

* Business-specific instructions.

* Response formatting.

* Prompt injection detection using Llama Prompt Guard.

**Implementation:**

A basic bakery assistant that responds to customer questions while following predefined business rules.

### Day 2 – API Integration and Conversational Chatbot

Develops an interactive chatbot using the OpenAI-compatible Groq API.

**Concepts covered:**

* API key configuration.

* Groq API integration.

* Python dictionaries.

* JSON serialization and deserialization.

* Functions and type hints.

* Python decorators.

* Conversation history.

* Temperature configuration.

* API error handling.

**Implementation:**

An interactive bakery chatbot that remembers recent conversation details and handles rate-limit and connection errors.

The chatbot accepts continuous customer input until the user enters `bye`, `exit`, or `quit`.

### Day 3 – LangChain and Automated Testing

Introduces LangChain for building modular and reusable LLM applications.

**Concepts covered:**

* ChatGroq.

* ChatPromptTemplate.

* MessagesPlaceholder.

* StrOutputParser.

* LangChain Expression Language (LCEL).

* Conversation history.

* CSV-based automated testing.

* Response validation.

**Implementation:**

A conversational chain that maintains customer context and evaluates generated responses against expected keywords.

The test file uses the following format:

```csv
question,must_include
What is the price of a cupcake?,80
Do you make eggless cakes?,eggless
What is the price of a plum cake?,500
```

The testing function displays PASS or FAIL for each question and calculates the overall pass percentage.

### Day 4 – AI Agents and Tool Calling

Develops an AI agent capable of selecting and executing external tools based on customer requests.

**Concepts covered:**

* AI agent creation.

* Tool calling.

* Function descriptions and docstrings.

* Pydantic data validation.

* Google account authentication.

* Google Sheets integration.

* Automated order management.

* Conversation memory.

* Exception handling.

**Tools implemented:**

| Tool | Functionality | 
| ----- | ----- | 
| `get_price()` | Calculates the total price of bakery products. | 
| `is_open()` | Retrieves bakery opening hours. | 
| `log_order()` | Validates and stores customer orders in Google Sheets. | 

**Implementation:**

An intelligent order assistant that retrieves accurate prices, checks opening hours, and collects customer details before saving orders.

### Day 5 – Retrieval-Augmented Generation and Memory

Enhances the bakery assistant with a knowledge retrieval system using ChromaDB.

**Concepts covered:**

* Retrieval-Augmented Generation (RAG).

* Vector databases.

* Semantic similarity search.

* Knowledge base creation.

* Document retrieval.

* LangGraph InMemorySaver.

* Thread-based conversation memory.

* Context-aware response generation.

**Implementation:**

A ChromaDB collection containing 12 bakery policies and frequently asked questions.

The `search_faq()` tool retrieves the three most relevant policy documents for a customer question.

**Knowledge base topics:**

* Delivery policies

* Payment methods

* Cancellation policies

* Photo cakes

* Advance notice

* Eggless cakes

* Allergens

* Cake storage

* Cake messages

* Candles

* Discounts

* Pickup timings

Independent conversation threads allow the agent to maintain separate conversation histories for different customers.

### Day 6 – LangGraph and Multi-Agent Workflows

Develops a structured AI workflow that classifies customer requests and routes them to specialized agents.

**Concepts covered:**

* LangGraph StateGraph.

* TypedDict state management.

* Pydantic structured output.

* Intent classification.

* Graph nodes and edges.

* Conditional routing.

* Specialized AI agents.

* Graph compilation.

* Mermaid workflow visualization.

* Execution streaming.

**Intent categories:**

| Intent | Description | 
| ----- | ----- | 
| `order` | Customer wants to purchase or book bakery products. | 
| `faq` | Customer asks about prices, timings, or policies. | 
| `other` | Greetings or unrelated customer messages. | 

**Specialized agents:**

* **FAQ Agent:** Uses `search_faq`, `get_price`, and `is_open` to answer customer questions.

* **Order Agent:** Uses `get_price` and `log_order` to process customer orders.

* **Other Handler:** Returns a predefined friendly bakery response.

## System Architecture

```mermaid
flowchart TD
    A[Customer Message] --> B[Intent Classifier]
    B --> C{Customer Intent}
    C -->|FAQ| D[FAQ Agent]
    C -->|Order| E[Order Agent]
    C -->|Other| F[Other Handler]
    D --> G[Search FAQ - ChromaDB]
    D --> H[Price and Opening Hours Tools]
    E --> I[Calculate Price]
    E --> J[Validate and Save Order]
    J --> K[Google Sheets]
    G --> L[Customer Response]
    H --> L
    I --> L
    K --> L
    F --> L
    L --> M[END]
```

## Bakery Menu

| Product | Price | 
| ----- | ----- | 
| Plum Cake | ₹500 | 
| Chocolate Cake | ₹650 | 
| Cupcake | ₹80 | 

## Bakery Business Rules

* Regular orders require 24 hours' advance notice.

* Custom designs and photo cakes require 48 hours' notice.

* All cakes have eggless versions at the same price.

* Delivery is available within 5 km of the bakery.

* Delivery costs ₹50 and is free for orders above ₹1,000.

* UPI and cash payments are accepted.

* Orders above ₹1,000 require a 50% advance through UPI.

* Cancellation is free up to 12 hours before pickup.

* Bulk-order discounts require the owner's approval.

## Opening Hours

| Days | Timings | 
| ----- | ----- | 
| Monday – Saturday | 9 AM – 8 PM | 
| Sunday | 10 AM – 6 PM | 

## Installation and Setup

### Step 1: Open the Notebook

Open `agenticAI_Day1_6.ipynb` in Google Colab.

### Step 2: Install Dependencies

```bash
pip install langchain langchain-core langchain-groq langgraph openai groq chromadb gspread pydantic typing-extensions
```

The notebook also includes specific OpenTelemetry dependency versions for the ChromaDB setup.

### Step 3: Configure the Groq API Key

1. Visit <https://console.groq.com/>

2. Create a Groq account.

3. Generate an API key.

4. Open the Secrets section in Google Colab.

5. Add a secret named `GROQ_API_KEY`.

6. Enable notebook access.

```python
import os
from google.colab import userdata

os.environ["GROQ_API_KEY"] = userdata.get("GROQ_API_KEY")
```

### Step 4: Initialize the Language Model

```python
from langchain_groq import ChatGroq

llm = ChatGroq(
    model="openai/gpt-oss-120b",
    temperature=0.3
)
```

### Step 5: Configure Google Sheets

Authenticate your Google account using the authentication cell.

Create a spreadsheet named `Sweet Crumbs Orders` using the notebook's Google Sheets setup code.

The spreadsheet contains the following columns:

```text
name | item | qty | date | eggless | total
```

Create the spreadsheet only once. For subsequent executions, open the existing spreadsheet instead of creating another one.

### Step 6: Configure the Knowledge Base

Run the Day 5 cells to create the ChromaDB collection and store the bakery FAQs.

### Step 7: Execute the LangGraph Workflow

Run the Day 6 cells to initialize the intent classifier, specialized agents, and conditional workflow.

Make sure the tools defined in Day 4 and Day 5 are initialized before executing the final workflow.

## Example Interactions

### Price Enquiry

**Customer:** How much are two chocolate cakes?

**Expected response:** Two chocolate cakes cost ₹1,300.

### Order Booking

**Customer:** I'm Ravi. Book two eggless plum cakes for 24 Dec.

**Expected response:** Your order for two eggless plum cakes for 24 Dec has been saved. The total is ₹1,000.

### Policy Enquiry

**Customer:** Do you deliver to my house?

**Expected response:** We deliver within 5 km of the bakery. Delivery costs ₹50 and is free for orders above ₹1,000.

### Greeting

**Customer:** Good morning!

**Response:** Hello from Sweet Crumbs! I can help with cakes, prices, orders, and our policies.

## Project Structure

```text
Agentic-AI/
|
|-- agenticAI_Day1_6.ipynb
|-- README.md
```

## Learning Roadmap

| Day | Topic | Outcome | 
| ----- | ----- | ----- | 
| Day 1 | LLMs and Prompt Engineering | Basic AI assistant | 
| Day 2 | API Integration and Python | Conversational chatbot | 
| Day 3 | LangChain | Modular conversational chain and testing | 
| Day 4 | AI Agents and Tool Calling | Automated order management | 
| Day 5 | RAG and Memory | Knowledge-based AI assistant | 
| Day 6 | LangGraph | Intent-based multi-agent workflow | 

## Current Limitations

* Conversation memory is temporary and stored in memory.

* The final Day 6 workflow does not integrate the thread-based memory implemented in Day 5.

* Pickup dates are stored as customer-provided text.

* Advance notice requirements are not programmatically validated.

* CSV-based testing checks keywords rather than complete response accuracy.

* The application requires internet access and valid API credentials.

* Earlier demonstration cells and package installations may require adjustments before running the entire notebook sequentially.

## Future Enhancements

* Streamlit-based chatbot interface.

* WhatsApp chatbot integration.

* Persistent conversation memory.

* Database integration for customer profiles.

* Online payment integration.

* Human-in-the-loop approval for orders.

* Automated order cancellation and modification.

* Pickup date validation.

* Inventory management.

* Email and SMS notifications.

* Advanced RAG evaluation.

* Cloud deployment.

* Agent monitoring and analytics.

## Learning Outcomes

Through this project, I gained practical knowledge of:

* Large Language Models

* Prompt Engineering

* Prompt Injection Detection

* API Integration

* LangChain

* LangGraph

* AI Agents

* Tool Calling

* Structured Output

* Retrieval-Augmented Generation

* Vector Databases

* Conversational Memory

* Intent Classification

* Conditional Routing

* Multi-Agent Architecture

* Business Process Automation

## Conclusion

The Agentic AI Day 1 to Day 6 project demonstrates the progressive development of an intelligent AI assistant, starting from basic LLM interactions and advancing toward a multi-agent workflow.

By integrating LangChain, LangGraph, Groq, ChromaDB, and Google Sheets, the project demonstrates how Agentic AI can automate customer support, knowledge retrieval, and order management for real-world businesses.