# AI Support Ticket Triage Automation

An n8n workflow that automatically reads incoming customer support messages,
validates them, classifies them using AI, and routes them appropriately —
eliminating the need for someone to manually read, sort, and respond to
every incoming request.

![Workflow Diagram](workflow-diagram.png)

## What it does

1. **Webhook intake** — receives customer submissions (name, email, message)
   from a web form.
2. **Validation** — checks for required fields and a properly formatted
   email before proceeding.
3. **AI classification** — uses an AI model to determine:
   - the message's language
   - a short summary of the issue
   - urgency level (high / medium / low)
   - which department should handle it (billing / technical / general)
4. **Conditional routing**:
   - **Urgent tickets** → posted instantly to a Slack channel for immediate
     human attention
   - **Non-urgent tickets** → logged into a database for normal follow-up
5. **Automated reply** — the customer receives an acknowledgment email
   either way, summarizing what was understood and confirming their
   request was received.

## Workflow diagram## Tech stack

- **n8n** — workflow orchestration
- **Groq API** — AI-powered message classification
- **Slack API** — urgent ticket alerts
- **Supabase (PostgreSQL)** — ticket logging
- **Gmail API** — automated customer replies

## Use cases

This pattern (webhook → AI classification → conditional routing →
automated response) can be adapted for:
- Lead qualification and routing
- Job application screening
- Content moderation queues
- E-commerce order issue triage
- Appointment/booking request sorting
- Internal IT/HR helpdesk ticketing

## Files

- `Support Ticket Triage (Webhook → OpenAI → Slack-DB → Gmail).json` —
  importable n8n workflow file
