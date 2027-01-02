# Part 03 – E-commerce Customer Support AI using Ollama

## Overview

This project demonstrates the development of an AI-powered E-commerce Customer Support Chatbot using **Ollama, Llama 3.2 1B, Python and Gradio**.

The chatbot acts as a virtual customer support assistant for a fictional e-commerce company called **ShopEase**.

It helps customers with product-related enquiries, return and refund policies, delivery and shipping questions, payment-related issues and general customer support.

The application uses a locally hosted Large Language Model (LLM) through Ollama and provides an interactive chatbot interface using Gradio.

## Objectives

- Understand how to integrate locally hosted LLMs using Ollama.
- Connect Ollama with Python using the OpenAI-compatible API.
- Implement system prompt engineering.
- Maintain conversation history across multiple interactions.
- Generate streaming responses.
- Develop an interactive chatbot using Gradio.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Ollama | Local LLM execution |
| Llama 3.2 1B | Language model |
| OpenAI Python SDK | API communication with Ollama |
| Gradio | Chatbot user interface |

## Project Architecture

The application follows this workflow:

1. **User Input:** Customer enters a question through the Gradio chatbot interface.
2. **Conversation History:** Previous user and assistant messages are collected using Gradio's history parameter.
3. **System Prompt:** Defines the chatbot's role, responsibilities, company policies and behavioural guidelines.
4. **Ollama API:** Sends the complete conversation to the locally hosted Llama 3.2 1B model.
5. **Streaming Response:** The model generates responses incrementally.
6. **Gradio Interface:** Displays the generated response to the customer.

## Features Implemented

### 1. Ollama Integration

- Connected Python to the locally running Ollama server.
- Used the OpenAI-compatible API interface.
- Integrated the Llama 3.2 1B model.

### 2. System Prompt Engineering

Defined a system message to establish the chatbot as a professional ShopEase customer support assistant.

The system prompt specifies:

- Customer support responsibilities.
- Return and refund policies.
- Delivery and shipping information.
- Payment-related assistance.
- Customer communication guidelines.

### 3. Conversation History Management

Implemented conversation history using Gradio's `history` parameter.

Previous user and assistant messages are converted into the required message format and passed to the LLM with every new request.

This allows the chatbot to understand follow-up questions within the current conversation.

### 4. Streaming Responses

Implemented streaming using:

```python
stream=True
```

The response is generated incrementally using Python's `yield` statement.

This allows customers to see the response progressively instead of waiting for the entire response to finish.

### 5. Interactive Chatbot Interface

Used Gradio's `ChatInterface` to create an interactive web-based chatbot.

## ShopEase Company Policies

The chatbot operates using the following fictional company policies:

| Policy | Details |
|---|---|
| Return Policy | Return requests accepted within 7 days of delivery |
| Refund Processing | 5–7 business days after approval |
| Standard Delivery | 3–5 business days |
| Order Enquiries | Customers must provide their order ID |

**Note:** These policies are demonstration instructions defined in the system prompt, not verified policies of a real e-commerce company.

## Installation and Setup

### Prerequisites

- Python installed.
- Ollama installed and running.
- Llama 3.2 1B model downloaded.
- VS Code or Jupyter Notebook.

### Step 1: Activate Conda Environment

```bash
conda activate LLM_Practice
```

### Step 2: Install Dependencies

```bash
pip install openai gradio ipython
```

### Step 3: Download the Ollama Model

```bash
ollama pull llama3.2:1b
```

### Step 4: Verify the Model

```bash
ollama list
```

### Step 5: Run the Notebook

Open the following notebook in VS Code or Jupyter Notebook:

`ollama_ecommerce_customer_support.ipynb`

Execute the notebook cells to launch the chatbot.

## Example Customer Queries

Try the following questions:

1. What is your return policy?
2. How can I request a refund?
3. My delivery is delayed. Can you help?
4. My payment failed. What should I do?
5. What information do you need to check my order?
6. Can I cancel my order?

## Current Limitations

- The chatbot does not connect to a real product catalogue.
- It cannot retrieve actual customer order information.
- It cannot initiate refunds or cancellations.
- It does not integrate with a payment gateway.
- Conversation history is maintained within the current chat session, not stored as permanent customer memory.
- Response quality depends on the capabilities of the locally hosted Llama model.

## Future Enhancements

- Implement conditional prompting for different customer enquiries.
- Integrate a product catalogue using a database.
- Implement order-status lookup.
- Add tool calling for customer support workflows.
- Integrate Retrieval-Augmented Generation (RAG) for company documentation.
- Implement FastAPI for backend API development.
- Containerize and deploy the application using Docker.

## Learning Outcomes

Through this project, I explored:

- Local LLM integration using Ollama.
- OpenAI-compatible API communication.
- System prompt engineering.
- Conversation history management.
- Streaming LLM responses.
- Interactive chatbot development using Gradio.

## Author

**Buddhabhushan Chakre**

GitHub: https://github.com/bchakre

---

