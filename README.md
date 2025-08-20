# AI Chatbot n8n Workflow

This repository contains an n8n workflow for building a simple AI-powered chatbot using Google Gemini Chat and memory management.

## Overview

The workflow enables interactive chat sessions where user messages are received, processed by an AI agent, and responses are generated using Google Gemini Chat. The workflow also utilizes simple memory to maintain context across the conversation.

![1755723504206](image/README/1755723504206.png)

## Features

- Receives chat messages and triggers AI responses
- Integrates Google Gemini Chat for natural language understanding
- Maintains conversation context with simple memory
- Outputs responses in real-time

## How It Works

1. **When chat message received**: Triggers the workflow when a new chat message arrives.
2. **AI Agent**: Processes the message, interacts with memory, and generates a response using Google Gemini Chat.
3. **Google Gemini Chat: Simple Memory**: Stores and retrieves conversation context to enable personalized and coherent responses.
4. **Output**: Displays the AI's response to the user.

## Example Conversation

```
User: My name is Badar Khan
AI: Thank you, Badar Khan! It's nice to meet you.
User: now what is my name
AI: Your name is Badar Khan.
```

## Getting Started

1. Clone this repository.
2. Import the `ai chatbot n8n.json` workflow into your n8n instance.
3. Configure the Google Gemini Chat credentials as required.
4. Start the workflow and begin chatting!

## Files

- `ai chatbot n8n.json`: The n8n workflow file.
- `docs/workflow-screenshot.png`: Screenshot of the workflow editor and chat interface.

## License

This project is open-source and available under the MIT License.

Made with ❤️ by [Badar Khan](https://www.linkedin.com/in/badarkhannn/)
