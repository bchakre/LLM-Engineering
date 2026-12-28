# Gradio Basics

## Overview

This folder contains my hands-on learning and practice of **Gradio**, a Python library used to build interactive web interfaces for Python functions, Machine Learning models, and Generative AI applications.

The objective is to understand Gradio fundamentals before integrating it with OpenAI APIs and building LLM-powered applications.

## Project Structure

```text
Gradio Basics/
│
├── .gradio/
├── gradio_basic.ipynb
└── README.md
```

## Topics Covered

- Introduction to Gradio
- Creating interfaces using `gr.Interface()`
- Connecting Python functions with Gradio
- Understanding input and output components
- Using `gr.Textbox()` for user input and responses
- Understanding the Flag option
- Configuring `flagging_mode`
- Launching applications using `app.launch()`
- Automatically opening applications in the browser using `inbrowser=True`

## Installation

Install Gradio using pip:

```bash
pip install gradio
```

## Running the Notebook

1. Open the `LLM_SELF` project in VS Code.
2. Activate the `LLM_Practice` Conda environment.
3. Navigate to `02_OpenAI/Gradio Basics/`.
4. Open `gradio_basic.ipynb`.
5. Execute the notebook cells sequentially.

## Example: Basic Greeting Interface

```python
import gradio as gr

def function_name(name):
    return f"Hello {name}!"

app = gr.Interface(
    fn=function_name,
    inputs=gr.Textbox(label="Enter your name"),
    outputs=gr.Textbox(label="Response")
)

app.launch(inbrowser=True)
```

## Learning Objective

Develop a strong understanding of Gradio fundamentals and learn how to convert Python functions into interactive web applications.

These concepts will serve as a foundation for building user interfaces for OpenAI-powered applications, LLMs, and AI agents.

---

**Author:** Buddhabhushan Chakre

**GitHub Repository:** [LLM-Engineering](https://github.com/bchakre/LLM-Engineering)