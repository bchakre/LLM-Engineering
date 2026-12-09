# OpenAI – LLM API Implementation

## 1. Setup & Installation

### Install Python Dependencies

Navigate to the OpenAI directory:

```bash
cd 02_OpenAI
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

### Configure API Key

Create a `.env` file inside this directory:

```env
OPENAI_API_KEY=your_api_key_here
```

Load the API key using Python:

```python
import os
from dotenv import load_dotenv

load_dotenv()
api_key = os.getenv("OPENAI_API_KEY")
```

## 2. Practical Implementation

### Part 01 – Basic LLM Interaction

**Notebook:** [01_basic_openai_call.ipynb](Part_01_Basic_LLM_Interaction/01_basic_openai_call.ipynb)

**Model:** `gpt-5.4-nano`

**Implementation Details:**

- Load environment variables using `python-dotenv`.
- Retrieve API keys using Python's `os` module.
- Initialize the OpenAI Python client.
- Prepare messages using the Chat Completions format.
- Send requests to an OpenAI model.
- Configure reasoning effort.
- Generate and retrieve model responses.