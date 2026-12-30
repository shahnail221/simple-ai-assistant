# Simple AI Assistant using Python and Ollama

## Overview
A beginner-friendly AI project that connects Python with a locally running Large Language Model (LLM), Qwen3:4b, using Ollama's OpenAI-compatible API.

The application sends a message to the model and displays its generated response in the terminal.

## Tech Stack
- Python
- Ollama
- Qwen3:4b
- OpenAI Python SDK

## How It Works
1. Python initializes the OpenAI client.
2. The client connects to the local Ollama server.
3. A message is sent to the Qwen3:4b model.
4. Ollama processes the request using the model.
5. The generated response is returned to Python.
6. Python displays the response in the terminal.

## Project Structure

```text
simple-ai-assistant/
│
├── simple_ai_assistant.py
├── requirements.txt
└── README.md
```

## Prerequisites
- Python installed
- Ollama installed
- Qwen3:4b model downloaded

## Setup and Installation

### 1. Download the project
Download or clone this repository to your local machine.

### 2. Create a virtual environment

```powershell
python -m venv venv
```

### 3. Activate the virtual environment

For Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```powershell
pip install -r requirements.txt
```

### 5. Download the Qwen3 model

```powershell
ollama pull qwen3:4b
```

### 6. Run the application

Make sure Ollama is running, then execute:

```powershell
python simple_ai_assistant.py
```

## Note
- Ollama runs the LLM locally on your machine.
- The application uses the OpenAI Python SDK for API communication.
- No real OpenAI API key is required for this local Ollama setup.
- An internet connection may be required to download the model and dependencies.

## Future Improvements
- Dynamic user input
- Continuous conversations
- Conversation history
- Interactive chat interface
