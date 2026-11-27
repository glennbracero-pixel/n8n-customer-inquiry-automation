# Customer Inquiry Automation — n8n

A local business workflow automation project built with **n8n**, Google Forms, Google Sheets, Gmail, and Docker.

## Project Overview

This project automates the processing of customer inquiries for a fictional digital agency.

It captures customer submissions, validates email addresses, checks for returning customers, classifies inquiries using rule-based logic, updates a Google Sheets CRM, and creates Gmail follow-up drafts for Hot leads.

A separate Error Handler workflow records execution failures in Google Sheets.

## Workflow Architecture

1. Google Forms captures customer inquiries.
2. Google Sheets receives form submissions.
3. n8n validates customer email addresses and checks for duplicates.
4. Rule-based logic classifies inquiry categories and urgency.
5. Lead priority is assigned as Hot, Warm, or Cold.
6. Customer records are updated in Google Sheets.
7. Hot leads generate Gmail follow-up drafts.
8. A separate Error Handler captures workflow failures and logs them in Google Sheets.

## Technologies Used

- n8n Community Edition
- Docker Desktop
- Google Forms
- Google Sheets API
- Gmail API
- JavaScript
- Ollama local AI integration (experimental component)

## Key Features

- Automated customer inquiry processing
- Email validation
- Duplicate customer detection
- Rule-based lead classification
- Hot, Warm, and Cold lead prioritization
- Gmail follow-up draft generation
- Google Sheets CRM dashboard
- Separate error-handling workflow
- Automatic error logging

## Error Handling

The separate Error Handler workflow uses an Error Trigger node to capture workflow failures and records:

- Error timestamp
- Failed workflow
- Execution ID
- Error message
- Failed node
- Execution URL

The error logging workflow was tested successfully using a controlled test failure.

## Screenshots

See the `screenshots` folder for:

- [Main Workflow](screenshots/main-workflow.png)
- [Error Handler](screenshots/error-handler.png)
- [CRM Dashboard](screenshots/crm-dashboard.png)

## Workflow Files

The `workflows` folder contains sanitized JSON exports:

- [Main Customer Inquiry Workflow](workflows/Customer%20Inquiry%20Automation%20-%20Beginner%20Project.json)
- [Error Handler Workflow](workflows/Customer%20Inquiry%20Automation%20-%20Error%20Handler.json)

For installation and configuration instructions, see the [Setup Guide](documentation/SETUP-GUIDE.md).

**Important:** Credential references have been removed from the public copies. Anyone importing these workflows must configure their own Google credentials and connections.

## Setup Requirements

- Windows, Linux, or macOS
- Docker Desktop or Docker Engine
- n8n Community Edition
- Google account
- Google Forms, Sheets, and Gmail API access

This project runs locally using Docker. It is not a continuously hosted cloud service.

## Security and Human Approval

- Google credentials are not included in the exported workflows.
- Gmail messages are created as drafts only.
- A human must review and send all customer emails.
- No customer email is automatically sent.

## Limitations

- Lead classification uses deterministic keyword-based rules, not a trained predictive model.
- The project is a learning and portfolio prototype.
- It has not undergone production security, privacy, or reliability certification.
- The local n8n instance must be running for the automation to operate.

## Author

AI Automation Developer — Portfolio Project