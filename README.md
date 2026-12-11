# Automated Event Registration & PDF Ticket Generator

An automated workflow built in n8n that handles event registrations end-to-end—logging attendee details, generating personalized PDF tickets with unique QR codes, and emailing the tickets directly to guests upon signup.

## What it does

This workflow triggers the moment a guest submits an event registration form. It automatically logs their information into Google Sheets, duplicates a master Google Docs ticket template, injects the attendee's custom details (such as their name and Ticket ID), and fetches a unique QR code for entry verification. Finally, it exports the populated ticket as a PDF, saves a copy in Google Drive, and emails the ticket link directly to the attendee via Gmail.

**Example (screenshot below):** When a guest registers through the form, their record is immediately appended to the registration tracker, a personalized PDF ticket (`Full Name - Ticket ID.pdf`) is generated and archived in Drive, and an automated confirmation email containing their ticket link is delivered to their inbox.

## Architecture

* **Trigger:** n8n Form Trigger (`Event Registration`) captures incoming attendee submissions in real time
* **Data Logging:** Google Sheets (`Record Registered details`) appends or updates attendee details and assigns a Ticket ID
* **Template Cloning:** Google Drive (`Make a template copy`) duplicates the master Google Docs ticket template for each registrant
* **Dynamic Population:** Google Docs (`Change Custom Variable`) replaces placeholder variables with the attendee's specific registration data
* **QR Code Generation:** HTTP Request (`Get QR Code Image`) fetches a unique QR code image tied to the guest's registration
* **PDF Conversion & Storage:** Google Drive (`Download file` & `Upload file`) converts the customized Google Doc into a PDF (`Full Name - Ticket ID.pdf`) and uploads the final ticket to Drive
* **Guest Delivery:** Gmail (`Message Guest`) sends a personalized confirmation email with the ticket link directly to the attendee

## Why I built it

Manually creating, naming, and emailing personalized event tickets doesn't scale once registrations pick up, and manual data entry often leads to mismatched names or duplicate ticket IDs. I wanted a zero-touch system that turns a raw form submission into a verified, branded PDF ticket with a scannable QR code in seconds—eliminating administrative bottlenecks for event organizers.

## Proof it works

![Automated Event Registration & PDF Ticket Generator Workflow](e%20-%20ticket%20Generator.png)
