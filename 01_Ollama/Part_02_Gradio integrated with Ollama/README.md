# Ollama – Local LLM Development

## Overview

This section covers working with locally hosted Large Language Models (LLMs) using **Ollama**.

The goal is to understand how to interact with local LLMs using Python and build interactive AI applications using Gradio.

Ollama allows us to download and run LLMs locally without depending on external LLM APIs.

## Technologies Used

- Python
- Ollama
- OpenAI Python SDK
- Gradio
- Requests

## Project Structure

```text
Ollama/
│
├── Part_01_Basic_LLM_Interaction/
│   └── 01_basic_ollama_chat.ipynb
│
├── Part_02_Gradio_Integration_with_Ollama/
│   └── Ollama_interaction_using_gradio.ipynb
│
├── ollama.txt
├── requirements.txt
└── README.md
```

## Learning Modules

### Part 01 – Basic Ollama LLM Interaction

**Objective:** Learn how to communicate with locally running LLMs using Python.

Topics covered:
- Introduction to Ollama.
- Running LLMs locally.
- Connecting Python with Ollama.
- Sending prompts to a local model.
- Generating responses from an LLM.

### Part 02 – Gradio Integration with Ollama

**Objective:** Build an interactive web application using Gradio and a locally hosted LLM.

Topics covered:
- Connecting Ollama using the OpenAI-compatible API.
- Using the OpenAI Python SDK with a local model.
- Creating a Gradio interface.
- Accepting user prompts through a textbox.
- Displaying LLM responses using Markdown.
- Implementing streaming responses using Python generators and `yield`.

**Model used:** `qwen3.5:4b`

## Prerequisites

Before starting, make sure you have:

1. Python installed.
2. Ollama installed and running.
3. The required Ollama model downloaded.
4. VS Code or Jupyter Notebook installed.

## Installation

### 1. Install Ollama

Download Ollama from:

https://ollama.com/

### 2. Download the model

```bash
ollama pull qwen3.5:4b
```

### 3. Install Python dependencies

```bash
pip install -r requirements.txt
```

### 4. Verify Ollama

```bash
ollama list
```

## Key Learning Outcomes

After completing these modules, you will understand:

- How to run LLMs locally using Ollama.
- How to interact with local models using Python.
- How to use the OpenAI-compatible API.
- How to build an LLM-powered Gradio application.
- How streaming responses work.
- How to use Python generators with `yield`.

## Author

**Buddhabhushan Chakre**

GitHub: https://github.com/bchakre

---

*Part of my AI Engineer learning journey – exploring local LLMs and building practical AI applications.*