# Gemini – Basic LLM Interaction

## Overview

This section demonstrates how to interact with Google's Gemini Large Language Model (LLM) using Python and the OpenAI Python SDK.

Google provides an OpenAI-compatible API endpoint, which allows developers to use the OpenAI client library to communicate with Gemini models.

The implementation covers API authentication, environment variable management, sending prompts to Gemini, and extracting model-generated responses.

## Project Structure

```text
04_Gemini/
│
├── Part_01_Basic_gemini_interaction/
│   └── 01_basic.ipynb
│
├── .env
├── requirements.txt
└── README.md
```

## Technologies Used

- Python
- Google Gemini API
- OpenAI Python SDK
- python-dotenv
- Jupyter Notebook

## Concepts Covered

1. Connecting to Google's Gemini API.
2. Using the OpenAI-compatible API format.
3. Managing API keys using environment variables.
4. Loading environment variables using `python-dotenv`.
5. Creating an API client using the OpenAI SDK.
6. Sending user prompts to an LLM.
7. Extracting responses from the model.

## Installation

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Configure API Key

Create a `.env` file inside the `04_Gemini` directory:

```env
GOOGLE_API_KEY=your_google_api_key
```

Get your API key from [Google AI Studio](https://aistudio.google.com/apikey).

**Important:** Never upload your actual API key or `.env` file to GitHub.

### 3. Run the Notebook

Open the following notebook in Jupyter Notebook or VS Code:

`Part_01_Basic_gemini_interaction/01_basic.ipynb`

Execute the cells to connect to Gemini and generate responses.

## Requirements

The required Python libraries are listed in `requirements.txt`:

```text
openai
python-dotenv
```

## Learning Outcome

After completing this implementation, you will understand how to:

- Connect Python applications to Google's Gemini models.
- Use an OpenAI-compatible client to interact with another LLM provider.
- Securely manage API credentials.
- Send prompts and retrieve LLM-generated responses.

## Future Improvements

- Experiment with different Gemini models.
- Implement system and user message roles.
- Build multi-turn conversations.
- Explore prompt engineering.
- Develop practical GenAI applications.

---

