# Automated Meeting Scheduler

An AI-powered meeting scheduling automation built using n8n Cloud, Telegram, OpenAI, Google Calendar, Google Meet and Gmail.

## Project Overview

This project allows users to schedule meetings through natural-language messages sent to a Telegram bot.

The AI extracts meeting details, validates the information, creates a Google Calendar event, generates a Google Meet link and sends an email invitation.

## Technologies Used

- n8n Cloud – Workflow automation
- Telegram Bot API – User interaction
- OpenAI GPT – Meeting information extraction
- Google Calendar – Meeting scheduling
- Google Meet – Online meeting link
- Gmail – Email invitations
- JavaScript – Meeting detail validation

## Workflow

1. Receive a meeting request through Telegram.
2. Extract meeting details using OpenAI.
3. Validate meeting title, participant email, date, time and duration.
4. Check whether required information is available.
5. Create a Google Calendar event.
6. Generate and retrieve the Google Meet link.
7. Send the meeting invitation through Gmail.
8. Send confirmation to Telegram.

## Example Input

Schedule a meeting with Rahul.

Email: rahul@gmail.com  
Date: 20 December 2026  
Time: 4:00 PM  
Duration: 45 minutes  
Topic: AI Project Discussion

## Expected Output

- Meeting created in Google Calendar.
- Google Meet link generated.
- Email invitation sent to the participant.
- Telegram confirmation sent to the user.

## Project Files

- `ai-telegram-meeting-scheduler.json` – Exported n8n workflow.

## Setup Instructions

1. Download the workflow JSON file.
2. Import it into your n8n instance.
3. Configure Telegram Bot credentials.
4. Configure OpenAI API credentials.
5. Connect Google Calendar and Gmail.
6. Verify node settings and expressions.
7. Publish the workflow.

**Note:** Credentials and API keys must be configured separately in n8n. Never upload API keys, bot tokens or passwords to GitHub.

## Author

Developed as an AI-powered workflow automation project.
