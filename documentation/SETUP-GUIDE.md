# Setup Guide — Customer Inquiry Automation

## 1. Project Overview

This project demonstrates a local business inquiry automation workflow built with n8n Community Edition.

It connects Google Forms, Google Sheets, and Gmail to process incoming customer inquiries, classify leads using deterministic keyword rules, update a CRM spreadsheet, and create Gmail follow-up drafts for Hot leads.

A separate Error Handler workflow records workflow failures.

## 2. Requirements

- Windows, macOS, or Linux computer
- Docker Desktop (or Docker Engine)
- n8n Community Edition
- Google account
- Google Forms, Google Sheets, and Gmail access

## 3. Import the Workflows

1. Start your local n8n instance.
2. Open the n8n editor.
3. Import `Customer Inquiry Automation - Beginner Project.json`.
4. Import `Customer Inquiry Automation - Error Handler.json` as a separate workflow.
5. Review the nodes and connections before running either workflow.

## 4. Configure Google Credentials

The public workflow exports have had credential references removed for security.

To use the workflows, configure your own Google OAuth credentials in n8n.

You will need appropriate Google API access for:
- Google Sheets
- Google Drive
- Gmail

Connect your own Google account through n8n's credential settings. Never use credentials belonging to another person.

## 5. Configure Your Google Sheets

Create your own Google Form and response spreadsheet.

Create a separate CRM spreadsheet with the columns expected by the workflow.

Update the Google Sheets nodes to point to your own spreadsheets and worksheet tabs.

Review the field mappings before testing.

## 6. Configure Local Ollama

The main workflow includes an experimental HTTP Request integration with a local Ollama installation.

If you want to use this component, install Ollama and download a compatible model.

The workflow's local Docker-to-Windows connection uses:

`http://host.docker.internal:11434/api/chat`

Make sure Ollama is running on the host computer.

## 7. Configure Gmail Draft Creation

Connect your own Gmail account to the Gmail node.

The workflow is designed to create drafts for Hot leads. It does not automatically send emails.

Review every generated draft manually before sending.

## 8. Configure Error Handling

Review the Error Handler workflow and connect it to the appropriate error-handling configuration in n8n.

Test it with a controlled failure before relying on it.

## 9. Important Limitations

- This is a local learning and portfolio prototype, not a hosted 24/7 service.
- Lead classification uses deterministic keyword rules, not a trained predictive model.
- The Ollama integration is experimental and should not be described as the source of the deterministic classification.
- Google credentials and spreadsheet IDs must be configured by each user.
- Email drafts require human review.
- The sample screenshots are demonstrations, not live customer data.

## 10. Security

Do not publish Google OAuth client secrets, access tokens, passwords, private keys, or real customer information.

Use your own test data and credentials when reproducing this project.