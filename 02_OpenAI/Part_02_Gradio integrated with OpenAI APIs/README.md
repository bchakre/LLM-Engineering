# OpenAI Interaction Using Gradio

## Overview

This project demonstrates how to integrate OpenAI's API with Gradio to build an interactive AI-powered chatbot.

The application allows users to enter questions through a web interface and receive responses from an OpenAI language model.

It also implements **streaming responses**, allowing users to see the generated answer progressively instead of waiting for the entire response.

Additionally, this project demonstrates how to build a **context-aware AI shopping assistant** using system messages, conversation history, and dynamic prompt instructions.

## Technologies Used

- Python
- OpenAI API
- OpenAI Python SDK
- Gradio
- Python-dotenv
- Jupyter Notebook

## Project Structure

```text
Part_02_Gradio integrated with OpenAI APIs/
│
├── OpenAI_interaction_using_gradio.ipynb
├── OpenAI_shop_ai.ipynb
└── README.md
```

## Prerequisites

Before running this project, make sure you have:

1. Python installed.
2. An OpenAI API account.
3. A valid OpenAI API key.
4. Required Python libraries installed.

## Installation

### 1. Install Required Libraries

```bash
pip install openai gradio python-dotenv
```

### 2. Configure Environment Variables

Create a `.env` file in your project root directory.

Add your OpenAI API key:

```env
OPENAI_API_KEY=your_openai_api_key
```

**Important:** Never upload your actual `.env` file or API key to GitHub.

## Implementation

### 1. Load Environment Variables

```python
import os
from dotenv import load_dotenv

load_dotenv(override=True)

openai_api_key = os.getenv("OPENAI_API_KEY")
```

This loads the API key securely from the `.env` file.

### 2. Initialize OpenAI Client

```python
from openai import OpenAI

openai = OpenAI(api_key=openai_api_key)
```

The OpenAI client establishes communication with the OpenAI API.

### 3. Create a Streaming Function

```python
def gpt_stream(prompt):

    message = [
        {
            "role": "system",
            "content": "You are helpful assistant"
        },
        {
            "role": "user",
            "content": prompt
        }
    ]

    stream = openai.chat.completions.create(
        model="YOUR_SUPPORTED_MODEL",
        messages=message,
        reasoning_effort="low",
        stream=True
    )

    result = ""

    for chunk in stream:
        result += chunk.choices[0].delta.content or ""
        yield result
```

The function sends the user's question to the language model and receives the response in multiple chunks.

**Note:** Replace `YOUR_SUPPORTED_MODEL` with an actual model identifier that supports the Chat Completions API and the `reasoning_effort` parameter. Model availability depends on your API access.

### 4. Create Gradio Interface

Gradio is used to create the interactive web application.

The interface contains:

- Textbox: Accepts questions from users.
- Markdown: Displays the generated response.
- Examples: Provides predefined questions for quick testing.

### 5. Implement Streaming Output

The application uses:

```python
stream=True
```

This enables streaming responses from the API.

The Python `yield` statement progressively sends the accumulated response to the Gradio interface.

## OpenAI Shop AI Chatbot

The `OpenAI_shop_ai.ipynb` notebook demonstrates how to build an AI-powered shopping assistant for a clothing store using OpenAI API and Gradio.

The chatbot is designed to assist customers with product-related questions and encourage them to explore discounted products.

### 1. Define System Message

The system message defines the chatbot's behaviour and provides instructions about the store's products and discounts.

```python
system_message = """
You are a helpful assistant in a clothes store.
You should try to gently encourage the customer to try
items that are on sale.

Hats are 60% off, and most other items are 50% off.

Encourage the customer to buy hats if they are unsure
what to get.
"""
```

The system message acts as the primary instruction for the AI assistant.

### 2. Add Additional System Instructions

Additional instructions can be appended to the existing system message.

For example, when customers ask about shoes:

```python
system_message += """
If the customer asks for shoes, you should respond
that shoes are not on sale today, but remind the
customer to look at hats!
"""
```

This allows the chatbot to follow specific business rules when responding to customers.

### 3. Create Chat Callback Function

The `chat()` function acts as the callback function between the Gradio interface and the OpenAI API.

```python
def chat(message, history):

    history = [
        {"role": h["role"], "content": h["content"]}
        for h in history
    ]

    messages = (
        [{"role": "system", "content": system_message}]
        + history
        + [{"role": "user", "content": message}]
    )

    stream = openai.chat.completions.create(
        model="gpt-4.1-mini",
        messages=messages,
        stream=True
    )

    response = ""

    for chunk in stream:
        response += chunk.choices[0].delta.content or ""
        yield response
```

**Explanation:**

- `message`: Contains the latest message entered by the customer.
- `history`: Contains previous messages exchanged between the customer and chatbot.
- `messages`: Combines the system instructions, conversation history, and latest user message.
- `stream=True`: Enables streaming responses.
- `yield response`: Sends progressively generated responses to Gradio.

### 4. Dynamic System Messages (Conditional Prompting)

Dynamic system messages allow the chatbot to modify its instructions depending on the customer's input.

For example, if a customer asks about belts, the chatbot receives an additional instruction.

```python
relevant_system_message = system_message

if "belt" in message.lower():

    relevant_system_message += """
    The store does not sell belts; if you are asked
    for belts, be sure to point out other items on sale.
    """
```

**How it works:**

1. Start with the existing system message.
2. Check whether the customer's message contains the keyword `belt`.
3. If the condition is satisfied, append an additional instruction.
4. Send the updated system message to the OpenAI API.

This technique is called **Conditional Prompting**.

It allows developers to customize AI behaviour based on specific user inputs without changing the original system instructions.

### 5. Build the Complete Conversation

```python
messages = (
    [{"role": "system", "content": relevant_system_message}]
    + history
    + [{"role": "user", "content": message}]
)
```

The conversation consists of three components:

| Role | Purpose |
|---|---|
| system | Defines chatbot behaviour and instructions |
| user | Contains customer messages |
| assistant | Contains previous chatbot responses |

Conversation history helps the chatbot maintain context across multiple interactions.

### 6. Implement Streaming Responses

```python
stream = openai.chat.completions.create(
    model="gpt-4.1-mini",
    messages=messages,
    stream=True
)

result = ""

for chunk in stream:
    result += chunk.choices[0].delta.content or ""
    yield result
```

The API generates the response in multiple chunks.

The `yield` statement progressively returns the accumulated response to the Gradio interface.

### 7. Create Gradio ChatInterface

```python
gr.ChatInterface(fn=chat).launch()
```

**Explanation:**

- `gr.ChatInterface()`: Creates an interactive chatbot interface.
- `fn=chat`: Connects the chat callback function to Gradio.
- `.launch()`: Starts the chatbot web application.

## Key Concepts Covered

### 1. OpenAI API Integration

Learn how to connect Python applications with OpenAI language models using the OpenAI Python SDK.

### 2. System and User Messages

- `system`: Defines the assistant's behaviour and instructions.
- `user`: Contains the question or prompt provided by the user.

### 3. Streaming Responses

Streaming allows the application to receive and display generated text progressively.

### 4. Python Generators and Yield

The `yield` keyword allows a Python function to produce multiple results over time without returning only one final result.

### 5. Gradio

Gradio makes it easy to create interactive web interfaces for machine learning and AI applications.

### 6. Chat Callback Function

A callback function processes incoming user messages and generates chatbot responses.

### 7. Conversation History

Conversation history maintains previous interactions between the user and the chatbot, allowing the LLM to understand the ongoing conversation.

### 8. Dynamic System Messages

System instructions can be modified dynamically depending on user input.

### 9. Conditional Prompting

Conditional statements can be used to add specific instructions based on keywords or other conditions in the user's message.

### 10. Context-Aware AI Chatbot

Combining system messages, conversation history, and conditional prompting helps build more context-aware AI applications.

## How to Run

1. Activate your Python environment.
2. Make sure your `.env` file contains a valid API key.
3. Open the required Jupyter Notebook.
4. Execute all cells.
5. Open the Gradio-generated local URL.
6. Enter a question and observe the streaming response.

For the shopping assistant, try questions such as:

- I'm looking to buy a hat.
- Do you have shoes on sale?
- Do you sell belts?
- What would you recommend if I want to buy something on sale?

## Learning Outcomes

After completing this project, you will understand:

1. How to integrate OpenAI APIs with Python.
2. How to securely manage API keys using environment variables.
3. How to create interactive AI applications using Gradio.
4. How to implement streaming responses.
5. How to use Python generators and `yield`.
6. How to work with system and user messages.
7. How to maintain conversation history.
8. How to build a basic LLM-powered application.
9. How to implement dynamic system messages.
10. How to use conditional prompting to control AI behaviour.
11. How to develop a context-aware AI shopping assistant.

## Author

**Buddhabhushan Chakre**

GitHub: https://github.com/bchakre

---

*Part of my LLM Engineering learning journey, focusing on practical implementation of Large Language Models and AI-powered applications.*