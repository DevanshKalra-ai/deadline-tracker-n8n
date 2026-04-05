# Deadline Tracker — n8n Workflow

An n8n automation that lets you add assignment deadlines via Telegram and sends you a reminder 24 hours before they're due.

## How It Works

**Flow 1 — Add a Deadline (Telegram Bot)**
1. Send your Telegram bot a message in this format:
   ```
   Math Exam | 2026-04-10
   ```
2. The bot saves it to Google Sheets and confirms
3. If the format is wrong, it tells you what to fix

**Flow 2 — Daily Reminder (Scheduled)**
1. Runs every day at 9am
2. Checks Google Sheets for any deadlines due tomorrow
3. Sends you a Telegram reminder for each one
4. Marks them as reminded so you don't get duplicate messages

## Setup

### 1. Google Sheets
Create a sheet with these exact column headers in row 1:

| Assignment | Deadline | Reminded | Done |
|------------|----------|----------|------|

### 2. Telegram Bot
- Create a bot via [@BotFather](https://t.me/BotFather)
- Copy the bot token

### 3. n8n
1. Import `workflow.json` into n8n
2. Add your **Telegram Bot** credential (paste the bot token)
3. Add your **Google Sheets OAuth2** credential
4. In the Google Sheets nodes, replace `YOUR_GOOGLE_SHEET_ID` with your actual sheet ID
5. In the "Send Reminder" node, replace `YOUR_TELEGRAM_CHAT_ID` with your Telegram chat ID
6. Activate both workflows

### Getting your Telegram Chat ID
Send a message to your bot, then open:
```
https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates
```
Look for `"chat":{"id": XXXXXXX}` — that's your chat ID.

## Tech Stack
- [n8n](https://n8n.io) — workflow automation
- Telegram Bot API
- Google Sheets

## License
MIT
