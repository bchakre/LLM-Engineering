# Ollama – Local LLM Implementation

## 1. Setup & Installation

### Install Ollama

Download and install Ollama:

https://ollama.com/download

### Download LLM Model

Download Llama 3.2 (1B):

```bash
ollama pull llama3.2:1b
```

Verify the downloaded model:

```bash
ollama list
```

### Install Python Dependencies

Navigate to the Ollama directory:

```bash
cd 01_Ollama
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## 2. Practical Implementation

### Part 01 – Basic LLM Interaction

**Notebook:** [01_basic_ollama_call.ipynb](Part_01_Basic_LLM_Interaction/01_basic_ollama_call.ipynb)

**Model:** `llama3.2:1b`

**Implementation Details:**

- Check Ollama server connectivity using Requests.
- Connect Python with the locally running Ollama server.
- Configure the OpenAI Python SDK with Ollama's OpenAI-compatible API endpoint.
- Initialize the LLM client using a custom base URL.
- Send messages using system and user roles.
- Generate responses from a locally running LLM.
- Retrieve generated responses using the API response object.