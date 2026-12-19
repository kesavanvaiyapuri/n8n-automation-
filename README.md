# AI-Powered Student Management & Leave Assistant

An intelligent student support and management automation system built using **n8n, AI Agents, Telegram, and Google Sheets**.

The system enables students to retrieve academic information and submit leave applications through a conversational Telegram bot.

## Overview

Managing student information and leave applications manually can be time-consuming.

This project demonstrates how AI-powered workflow automation can simplify these processes by connecting Telegram, AI models, and Google Sheets into a unified system.

## Key Features

### Student Information Retrieval
- Retrieve student records using Roll Numbers.
- Search student information in Google Sheets.
- Display matching student details.
- Handle unavailable student records.

### Automated Leave Application
- Submit leave requests through Telegram.
- Collect student Roll Number.
- Capture leave reason and leave dates.
- Store applications in Google Sheets.
- Automatically assign Pending status.

### Mentor-Based Approval
- Maintain leave requests separately.
- Allow authorized mentors to review applications.
- Support Pending, Approved, and Rejected statuses.
- Provide a foundation for automated status notifications.

### AI-Powered Interaction
- Natural-language conversations through Telegram.
- AI Agent-based request processing.
- Flexible AI model integration.
- Configurable AI model providers.

## Technology Stack

| Component | Technology |
|---|---|
| Workflow Automation | n8n |
| AI Agent | n8n AI Agent |
| Current AI Provider | Google Gemini |
| AI Integration | Gemini API |
| Messaging Platform | Telegram Bot API |
| Data Storage | Google Sheets |
| Integration | Google Sheets API |

## AI Provider Flexibility

The project is designed to support different compatible AI model providers.

Possible integrations include:

- Google Gemini
- Groq
- OpenAI
- Other supported AI APIs

The AI provider can be changed through n8n model configuration, depending on API compatibility, availability, and usage limits.

## Workflow Architecture

```text
Student
   |
   v
Telegram Bot
   |
   v
Telegram Trigger
   |
   v
n8n AI Agent
   |
   v
Google Gemini API
   |
   v
Request Processing
   |
   +---------------------+
   |                     |
   v                     v
Student Details      Leave Application
   |                     |
   v                     v
Google Sheets        Google Sheets
                         |
                         v
                    Mentor Review
```

## Project Structure

```text
n8n-ai-telegram-assistant/
│
├── README.md
│
├── docs/
│   └── workflow-explanation.md
│
├── screenshots/
│   ├── part-1/
│   └── part-2/
│
├── workflow/
│   └── telegram-ai-agent.json
│
└── .gitignore
```

## Setup & Configuration

1. Create a Telegram Bot using BotFather.
2. Set up an n8n account.
3. Configure Telegram Trigger.
4. Generate an API key from a supported AI provider.
5. Configure the AI model in n8n.
6. Connect the AI Agent.
7. Configure the Student Details Google