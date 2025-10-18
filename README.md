# Quote-Push-Notifier-Using-N8N
A scheduled low-code automation workflow built with n8n that fetches a daily inspirational quote from the ZenQuotes API and delivers it as a mobile push notification via Pushover.

# 🤖 Automated Daily Inspirational Quote Push Notifier

This project is a scheduled automation workflow built with **n8n** that fetches a random inspirational quote from a public API, formats the text, and delivers it directly to a mobile device via the **Pushover** notification service.

## 🌟 Project Goal

The primary objective was to build a foundational automation to demonstrate skills in **API integration** and **workflow logic**, covering:

1.  **Scheduled Triggers:** Running a workflow at a specific, recurring time.
2.  **API Consumption:** Making `GET` requests to a public REST API (ZenQuotes).
3.  **Data Transformation:** Parsing API response data (`$json.q`, `$json.a`) and constructing a custom message string.
4.  **Third-Party Integration:** Sending a mobile push notification using a dedicated service.

---

## ⚙️ Workflow Overview

The automation runs linearly through four main nodes:

| Step | Node | Function | Key Configuration |
| :--- | :--- | :--- | :--- |
| **1. Trigger** | **Schedule** | Sets the recurrence for the workflow. | Configured to run **"Every day"** at the desired time (e.g., `08:00`). |
| **2. Fetch Data** | **HTTP Request** | Calls a public API to retrieve a quote. | **URL:** `https://zenquotes.io/api/random` |
| **3. Format Data** | **Set** | Extracts the quote and author, then formats the final message. | **Expression:** `{{ $json.q }} - {{ $json.a }}` |
| **4. Send Alert** | **Pushover** | Sends the formatted message as a mobile push notification. | Uses the required **User Key** and **Application Token**. |

---

## 🚀 Setup and Installation

To run this workflow, you need an active n8n instance and a free Pushover account (which requires a one-time purchase of their mobile app).

### 1. Download and Import

* Download the workflow file Quote Push Notifier.json from this repository.
* Import the file into your n8n workspace.

### 2. Pushover Key Requirements

You must obtain two unique IDs from your Pushover account:
To do this first create a pushover account which is free and also make sure you have installed pushover mobile application to get message notified to your mobile

* **User Key (starts with `u`):** Used to identify *your* device for receiving notifications.
* **Application Token (starts with `a`):** Used to identify the *n8n workflow* as the sending application.

### 3. Configure n8n Credentials

1.  In n8n, navigate to the **Credentials** section.
2.  Create a new **Pushover** credential.
3.  Paste your **User Key** (the one starting with `u`) into the `User Key` field and save.

### 4. Configure the Pushover Node

1.  Open the imported workflow and click the **Pushover node**.
2.  Select the Pushover Credential you just created.
3.  In the node's settings, paste your **Application Token** (the one starting with `a`) into the appropriate field.
4.  You can also modify the message text directly in the Pushover node (Title and Message fields) and change the timing/schedule in the first node (Schedule).

### 5. Activation

Save the workflow and toggle it to **"Active."** The automation is now live and will deliver a quote to your device every day at the scheduled time!

