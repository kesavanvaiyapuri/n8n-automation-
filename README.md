# 🤖 AI-Powered Student Management & Leave Assistant


An AI-powered Telegram Student Assistant built using **n8n, Google Gemini AI, and Google Sheets** to automate student information lookup, leave applications, and mentor approval workflows.

## 📌 Project Overview

This project simplifies student management through an intelligent Telegram chatbot. Students can retrieve their academic information and submit leave applications through a conversational interface.

The automation workflow connects Telegram, an AI Agent, and Google Sheets to manage student requests efficiently.

## ✨ Key Features

### 1. Student Details Lookup
- Retrieve student information using Roll Number.
- Search student records from Google Sheets.
- Display available student details.
- Handle invalid Roll Numbers.

### 2. Leave Application
- Submit leave requests through Telegram.
- Collect student Roll Number and leave reason.
- Capture leave start and end dates.
- Automatically retrieve student information.
- Store applications in a separate Google Sheet.
- Set the initial approval status to **Pending**.

### 3. Mentor Approval
- Mentors can review leave applications.
- Update requests as Approved or Rejected.
- Store mentor remarks and approval details.
- Maintain leave application records.

### 4. AI-Powered Chatbot
- Understand simple natural-language messages.
- Provide an interactive menu.
- Guide students step by step.
- Generate conversational responses using an AI model.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Telegram Bot API | Chatbot interface |
| Google Gemini AI | AI-powered responses |
| Google Sheets | Student data storage |
| Google Sheets API | Spreadsheet integration |

## ⚙️ Workflow Architecture

```text
       Student
          |
          v
      Telegram Bot
          |
          v
      n8n Workflow
          |
          v
     AI Agent + Gemini
          |
     +----+----+
     |         |
     v         v
Student     Leave
Details   Application
     |         |
     v         v
Google     Leave Requests
Sheets       Sheet
                |
                v
          Mentor Review
                |
                v
        Approval Status
```

## 📂 Project Structure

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

## 📸 Project Screenshots

Explore the `screenshots/` directory for workflow configurations and Telegram bot demonstrations.

## 🚀 Setup & Configuration

1. Create a Telegram Bot using BotFather.
2. Create an n8n account.
3. Configure Telegram Trigger credentials.
4. Add an AI Agent node.
5. Connect a supported AI Chat Model.
6. Configure Google Sheets credentials.
7. Connect the Student Details spreadsheet.
8. Connect the Leave Requests spreadsheet.
9. Test and activate the workflow.

## 🧠 AI Provider Support

Currently configured with **Google Gemini AI**.

The workflow can be adapted to other AI providers supported by n8n, including:
- Google Gemini
- Groq
- OpenAI

API availability, usage limits, and pricing depend on the selected provider.

## 🔐 Security

- Store API credentials securely in n8n.
- Never upload API keys or Telegram Bot Tokens.
- Use fictional student records for demonstrations.
- Restrict spreadsheet access to authorized users.

## 📈 Development Status

- [x] Telegram Bot Integration
- [x] AI Agent Integration
- [x] Student Details Lookup
- [x] Leave Application Flow
- [x] Google Sheets Integration
- [x] Project Documentation
- [ ] Automated Mentor Approval Notifications
- [ ] Advanced Reporting Dashboard

## 🔮 Future Enhancements

- Automated leave approval notifications.
- Student attendance management.
- Leave history tracking.
- Admin dashboard.
- Advanced student query handling.

## 👨‍💻 Author

**Kesavan V**

Artificial Intelligence & Data Science Student

GitHub: [@kesavanvaiyapuri](https://github.com/kesavanvaiyapuri)

---

⭐ If you find this project interesting, consider giving this repository a star!

*Built with n8n and AI as a workflow automation learning project.*
