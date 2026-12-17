# Dental Voice Booking Agent

A voice agent that checks availability and books dental appointments by phone conversation. Built with Retell AI, n8n and Google Calendar. This is a portfolio project.

**Demo video:** 

https://github.com/user-attachments/assets/4004c1f3-ed83-4061-b880-9842c626f973







## How it works

Caller → Retell AI voice agent → n8n webhook → Google Calendar → reply to caller

| Webhook | Input | What it does |
|---|---|---|
| `check-availability` | `service`, `date` | Returns free start times |
| `book-appointment` | `service`, `date`, `time`, `name`, `phone` | Books the appointment |

## Features
- Validates the service, date, time and caller details
- Rejects past times and times outside opening hours
- Checks the slot again just before booking, to reduce double bookings
- Protects both webhooks with header authentication

## Clinic rules
- Monday to Friday, 9:00 to 17:00 (`Europe/London`)
- Checkup, cleaning, consultation: 30 minutes
- Filling: 60 minutes

These are set at the top of the code nodes.

## Setup
1. In n8n, import `dental_voice_booking.json`.
2. Add a Header Auth credential to both webhook nodes.
3. Connect Google Calendar and select your calendar in the three calendar nodes.
4. Activate the workflow.
5. In Retell AI, create two custom functions that send POST requests to the webhook URLs, with the same authentication header.

## Limitations
- Two bookings made at exactly the same moment could still overlap
- Cannot cancel or reschedule appointments
- Public holidays are not handled
- The Retell agent configuration is not included in this repository
