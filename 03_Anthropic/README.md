
# 03 - Anthropic API Integration

## Overview

This module explores how to interact with Anthropic's Claude
models using Python.

It demonstrates two approaches:

1. OpenAI SDK with Anthropic's OpenAI-compatible API.
2. Native Anthropic Python SDK.

The objective is to understand how different LLM providers
can be accessed using Python libraries.

## Technologies Used

- Python
- Anthropic API
- Claude Sonnet 5.5
- OpenAI Python SDK
- Anthropic Python SDK
- Python Dotenv
- Jupyter Notebook

## Project Structure

03_Anthropic/
│
├── README.md
├── requirements.txt
├── .env
└── anthropic_basic_interaction.ipynb

## 1. OpenAI SDK with Anthropic Compatibility API

Anthropic provides an OpenAI-compatible API endpoint.

This allows developers to use the OpenAI Python SDK to
interact with Claude models.

### Implementation

- Import the OpenAI client.
- Configure Anthropic's API endpoint.
- Load the Anthropic API key.
- Send a request using Chat Completions.
- Extract and display the generated response.

### API Endpoint

https://api.anthropic.com/v1/

## 2. Native Anthropic Python SDK

The official Anthropic Python SDK provides direct access
to Claude's Messages API.

### Implementation

- Import Anthropic from the anthropic package.
- Initialize the Anthropic client.
- Send a message using client.messages.create().
- Configure the model and max_tokens.
- Extract the generated response.

## Installation

Clone the repository:

git clone https://github.com/bchakre/LLM-Engineering.git

Navigate to the Anthropic folder:

cd LLM-Engineering/03_Anthropic

Install dependencies:

pip install -r requirements.txt

## Environment Variables

Create a .env file in the appropriate project directory.

Add your Anthropic API key:

ANTHROPIC_API_KEY=your_anthropic_api_key

Never upload your .env file to GitHub.

Add .env to .gitignore.

## Learning Outcomes

After completing this module, you should understand:

- How to initialize an Anthropic client.
- How to interact with Claude models.
- How to use OpenAI SDK compatibility with Anthropic.
- Differences between OpenAI and Anthropic API structures.
- How to manage API keys using environment variables.
- How to retrieve and display LLM responses.

## Important Resources

- Anthropic Documentation:
  https://platform.claude.com/docs/

- Anthropic Python SDK:
  https://github.com/anthropics/anthropic-sdk-python

- OpenAI SDK:
  https://github.com/openai/openai-python

## Author

Buddhabhushan Chakre

GitHub:
https://github.com/bchakre
