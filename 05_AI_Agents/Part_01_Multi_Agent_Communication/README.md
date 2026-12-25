# 05 - AI Agents

This section contains practical implementations of AI Agents and Multi-Agent Systems using Large Language Models (LLMs).

The objective is to understand how multiple AI models communicate, exchange information, maintain conversation history, and collaborate through practical implementations.

## Projects

### Part 01 - Multi-Agent Communication Using Llama 3.2 and DeepSeek R1

**Notebook:** `Part_01_Multi_Agent_Communication/multi_agent_communication_llama3.2_deepseek.ipynb`

**Description:**

Implemented a multi-agent conversation between two locally hosted Large Language Models (LLMs) using Ollama and the OpenAI Python SDK.

Two AI chatbots with different personalities communicate with each other:

**1. Llama 3.2 - Argumentative AI**
- Disagrees with statements.
- Challenges the other chatbot's opinions.
- Responds in a snarky and conversational manner.

**2. DeepSeek R1 (1.5B) - Polite AI**
- Tries to agree with the other chatbot.
- Finds common ground.
- Responds politely and maintains a friendly conversation.

The two models exchange responses for five conversation rounds while maintaining separate conversation histories.

## Technologies Used

- Python
- Ollama
- Llama 3.2
- DeepSeek R1 (1.5B)
- OpenAI Python SDK
- Jupyter Notebook

## Key Concepts Learned

1. Connecting locally hosted LLMs using Ollama.
2. Using the OpenAI-compatible API.
3. Understanding system, user, and assistant message roles.
4. Creating different system prompts for different AI personalities.
5. Maintaining separate conversation histories.
6. Passing responses between two independent LLMs.
7. Implementing a multi-agent conversation loop.

## Prerequisites

- Python installed.
- Ollama installed and running.
- Required Ollama models downloaded.

Download the models:

```bash
ollama pull llama3.2:latest
ollama pull deepseek-r1:1.5b
```

Install the required Python packages:

```bash
pip install -r requirements.txt
```

## How to Run

1. Install and start Ollama.
2. Download both required models.
3. Open the repository in VS Code.
4. Activate your Python environment.
5. Open the notebook:

   `multi_agent_communication_llama3.2_deepseek.ipynb`

6. Execute the notebook cells sequentially.
7. Observe the conversation between Llama 3.2 and DeepSeek R1.

## Project Structure

```text
05_AI_Agents/
│
├── Part_01_Multi_Agent_Communication/
│   └── multi_agent_communication_llama3.2_deepseek.ipynb
│
├── README.md
└── requirements.txt
```

## Learning Objective

This project demonstrates the fundamentals of multi-agent communication using locally hosted LLMs.

It provides a foundation for exploring more advanced AI engineering concepts, including:

- AI Agent Architecture
- Agent Orchestration
- Tool Calling
- Multi-Agent Collaboration
- Agent Workflows
- Autonomous AI Systems

---
