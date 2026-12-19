# Workflow Architecture & Technical Documentation

## 1. Introduction

The AI-Powered Student Management & Leave Assistant is an automated student support solution developed using n8n, AI Agents, Telegram, and Google Sheets.

It provides a conversational interface for student information retrieval and leave application management.

## 2. System Architecture

The workflow follows this architecture:

1. Telegram receives student messages.
2. Telegram Trigger starts the n8n workflow.
3. AI Agent processes the incoming request.
4. Google Gemini API provides AI model capabilities.
5. The workflow identifies the requested operation.
6. Google Sheets retrieves or stores the required information.
7. Telegram delivers the response to the student.

## 3. Student Details Module

**Purpose:** Retrieve student information using a Roll Number.

Process:
1. Student selects Student Details.
2. Bot requests the Roll Number.
3. Student enters the Roll Number.
4. The workflow searches the Student Details Google Sheet.
5. Matching information is returned through Telegram.
6. If no record exists, the student receives an appropriate message.

## 4. Leave Application Module

**Purpose:** Automate leave request submission.

Process:
1. Student selects Apply for Leave.
2. Bot requests the Roll Number.
3. Student information is verified.
4. Leave reason is collected.
5. Leave start and end dates are collected.
6. The application is stored in the Leave Requests Google Sheet.
7. Approval Status is initialized as Pending.
8. A confirmation is sent after successful submission.

## 5. Mentor Approval Module

Mentors review submitted leave applications through the Leave Requests Google Sheet.

Supported statuses:

- Pending
- Approved
- Rejected

The mentor is responsible for reviewing and updating the application status.

Automated Telegram notifications based on approval decisions are planned enhancements.

## 6. AI Integration

Google Gemini is the currently configured AI model provider.

The AI Agent uses the configured model to understand messages and manage conversational interactions.

The architecture also supports other compatible AI providers, including Groq, OpenAI, and other supported APIs.

Provider selection depends on API compatibility, quotas, availability, and configuration.

## 7. Data Management

### Student Details Google Sheet
- Stores student records.
- Supports Roll Number-based lookup.
- Provides reference information for student verification.

### Leave Requests Google Sheet
- Stores leave applications.
- Maintains application details.
- Tracks approval status.
- Supports mentor review.

## 8. Security Considerations

- API credentials are stored securely in n8n.
- Telegram Bot Tokens must remain private.
- Student information must be protected.
- Mentor approval access must be restricted.
- Public workflow exports must not expose credentials.

## 9. Future Improvements

- Automated Telegram notifications.
- Mentor dashboard.
- Attendance management.
- Student performance analytics.
- Role-based access control.
- Improved error handling.
- Support for additional AI model providers.

## 10. Conclusion

This project demonstrates the practical application of AI and workflow automation in educational administration.

By integrating Telegram, n8n, Google Gemini, and Google Sheets, it provides an extensible foundation for student support and leave management automation.