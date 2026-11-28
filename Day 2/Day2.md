# Agentic AI – Prompt Engineering, Few-Shot Learning and Conversation Memory

## 📌 Overview

This project explores fundamental Agentic AI concepts through practical experiments using Python, Groq API and the GPT-OSS-20B model.

The project focuses on system prompt components, few-shot prompting, structured JSON responses, conversation memory and business-specific chatbot development.

The experiments use Sweet Crumbs Home Bakery and Elegant Styles Clothing Store as example businesses.

## 🎯 Objectives

- Understand the importance of rules in system prompts.
- Implement few-shot prompting for message classification.
- Generate and parse structured JSON responses.
- Explore conversation memory and context limitations.
- Understand Python dictionaries, functions and docstrings.
- Implement exception handling and decorators.
- Develop a customized business-specific AI chatbot.

## 🛠️ Technologies Used

- Python
- Google Colab
- Groq API
- GPT-OSS-20B
- JSON
- Functools
- Prompt Engineering

## 🧪 Tasks and Experiments

### Task 1: System Prompt Components

Explored how rules in a system prompt influence chatbot responses.

The following question was tested under two conditions:

**Customer Question:** Can you deliver in 1 hour?

- System prompt without RULES.
- System prompt with RULES.

The responses are compared to understand whether explicit rules help prevent unsupported delivery promises.

#### Concepts Covered

- Role-based prompting
- Factual grounding
- Prompt constraints
- AI guardrails
- Response formatting

**Learning Outcome:** Understand the importance of system prompt rules in controlling AI behaviour and improving response reliability.

### Task 2: Few-Shot Prompting

Developed a customer message classifier by providing three labelled examples in the prompt.

#### Classification Categories

- Order
- Inquiry
- Complaint

#### Training Examples

| Customer Message | Category |
|---|---|
| I want to order a chocolate cake. | Order |
| What is the price of a cupcake? | Inquiry |
| My cake arrived damaged. | Complaint |

#### Test Messages

| Customer Message | Expected Category |
|---|---|
| I want six cupcakes. | Order |
| Do you make eggless chocolate cakes? | Inquiry |
| The cake I received was damaged. | Complaint |
| How much does a plum cake cost? | Inquiry |
| Please book two chocolate cakes. | Order |

**Learning Outcome:** Understand how providing a small number of examples helps an LLM perform classification tasks without additional model training.

### Task 3: Structured JSON Output

Implemented structured order extraction from natural language customer messages.

#### Required JSON Fields

| Field | Description |
|---|---|
| `name` | Customer name |
| `item` | Ordered product |
| `qty` | Product quantity |
| `date` | Required delivery date |
| `eggless` | Eggless preference |

#### Example JSON Response

```json
{
    "name": "Ravi",
    "item": "chocolate cake",
    "qty": 2,
    "date": "2026-12-05",
    "eggless": true
}
```

The generated response is converted into a Python object using `json.loads()`.

```python
try:
    order = json.loads(response)
    print(order)

except json.JSONDecodeError:
    print("Invalid JSON response")
```

#### Concepts Covered

- Structured LLM outputs
- JSON serialization and deserialization
- Data extraction
- Exception handling
- Machine-readable responses

**Learning Outcome:** Understand how AI-generated responses can be converted into structured data for application integration and automation.

### Task 4: Conversation Memory

Implemented conversation history using a Python list and experimented with a limited context window.

```python
MAX_TURNS = 2
```

#### Experiment Procedure

1. Introduce the customer's name to the chatbot.
2. Continue the conversation for three turns.
3. Ask the chatbot to recall the customer's name.
4. Observe whether the chatbot remembers the information.

#### Expected Observation

When the earlier message containing the customer's name falls outside the retained context window, the chatbot may no longer remember it.

The complete conversation may still exist in the Python history list, but only the most recent messages are sent to the model.

In this implementation, `MAX_TURNS = 2` retains two individual conversation messages rather than two complete user-assistant exchanges.

#### Concepts Covered

- Short-term conversation memory
- Conversation history
- Sliding context window
- Context limitations
- Token optimization

**Learning Outcome:** Understand how conversation history affects an LLM's ability to remember previously shared information.

### Task 5: Business-Specific AI Chatbot

Developed a customized AI customer support assistant for **Elegant Styles Clothing Store**.

#### Product Catalogue

| Product | Price |
|---|---:|
| Cotton Kurti | ₹399 |
| Saree | ₹999 |
| Dress | ₹799 |
| Leggings | ₹249 |
| Dupatta | ₹199 |

#### Business Policies

- Free delivery on orders above ₹999.
- Returns accepted within 7 days of delivery.
- Cash on delivery and UPI payment options.
- Customer support in English and Telugu.

#### Product Catalogue Using Python Dictionary

```python
CATALOGUE = {
    "cotton kurti": 399,
    "saree": 999,
    "dress": 799,
    "leggings": 249,
    "dupatta": 199
}
```

#### Price Calculation Function

```python
def get_price(item: str, qty: int = 1) -> int:
    """Return the total price of the selected product."""
    return CATALOGUE[item.lower().strip()] * qty
```

#### System Prompt Components

- **ROLE:** Defines the chatbot's responsibility.
- **FACTS:** Contains product prices and business policies.
- **RULES:** Prevents unsupported claims and incorrect promises.
- **FORMAT:** Defines response length, language and tone.

#### Additional Features

- Function execution logging using decorators.
- Conversation history management.
- API rate-limit error handling.
- API connection error handling.
- Interactive customer conversations.

**Learning Outcome:** Combine Python programming and prompt engineering concepts to develop a practical business-specific AI assistant.

## ✨ Key Features

- Structured system prompts
- Few-shot message classification
- JSON generation and parsing
- Conversation memory management
- Dynamic product catalogue
- Product price calculation
- Python decorators and docstrings
- Exception handling
- Multilingual customer support
- Interactive chatbot interface

## ⚙️ Installation and Setup

### Step 1: Install the Required Library

```bash
pip install groq
```

### Step 2: Generate a Groq API Key

Visit:

https://console.groq.com/keys

### Step 3: Configure Google Colab Secrets

Create a secret named:

```text
GROQ_API_KEY
```

Add your API key and enable notebook access.

### Step 4: Initialize the Groq Client

```python
from groq import Groq
from google.colab import userdata

client = Groq(
    api_key=userdata.get("GROQ_API_KEY")
)

MODEL = "openai/gpt-oss-20b"
```

### Step 5: Run the Notebook

Execute the notebook cells sequentially to perform all five experiments and interact with the customized chatbot.

## 📚 Key Concepts Learned

| Concept | Description |
|---|---|
| System Prompt | Defines the role, facts, rules and response format |
| Prompt Engineering | Designs effective instructions for LLMs |
| Few-Shot Prompting | Provides examples to guide model responses |
| Classification | Categorizes customer messages |
| Structured Output | Generates machine-readable responses |
| JSON Parsing | Converts JSON strings into Python objects |
| Conversation Memory | Maintains context across interactions |
| Sliding Window | Limits the conversation history sent to the model |
| Dictionary | Stores structured business information |
| Docstring | Documents the purpose of a function |
| Decorator | Extends function behaviour |
| Type Hints | Specifies expected data types |
| Exception Handling | Handles runtime and API errors |
| Guardrails | Helps restrict unwanted AI behaviour |

## 🔐 Security

- API credentials are managed using Google Colab Secrets.
- API keys should never be hardcoded or uploaded to GitHub.
- System prompt rules help reduce unsupported business claims.
- Exception handling helps manage API failures gracefully.

## ⚠️ Current Limitations

- Conversation memory is lost when the runtime restarts.
- Older messages may be excluded from the model's context window.
- AI-generated JSON may require additional validation.
- Few-shot classification may produce incorrect predictions.
- Price calculation functions are executed independently.
- Automatic tool calling is not yet implemented.

## 🚀 Future Enhancements

- Implement automatic function and tool calling.
- Integrate LangChain and LangGraph.
- Add persistent conversation memory.
- Implement JSON schema validation.
- Integrate databases for customer and order management.
- Implement Retrieval-Augmented Generation (RAG).
- Develop tool-enabled AI agents.
- Build a web-based chatbot interface.
- Automate customer support and order processing.

## 📝 Conclusion

This project provides hands-on experience with prompt engineering, few-shot prompting, structured JSON outputs, conversation memory and business-specific chatbot development.

These experiments establish a strong foundation for learning advanced Agentic AI concepts, tool calling, intelligent agents and real-world AI automation systems.

---

⭐ Part of my Agentic AI Learning Journey.