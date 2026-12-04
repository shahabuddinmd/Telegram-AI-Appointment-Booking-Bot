# 📅 Telegram AI Appointment Booking Assistant (n8n & Google Sheets)

An intelligent, conversational appointment scheduling assistant built with **n8n**, **Google Gemini AI**, **Telegram Bot API**, and **Google Sheets** for real-time slot booking, rescheduling, and cancellations.

## ✨ Key Features
- **Smart Slot Calculation:** Automates 7-day availability checks, filtering out off-days and already booked slots in real time.
- **Conversational AI Interface:** Uses Google Gemini with session memory to handle multi-step booking conversations naturally.
- **Full Booking Lifecycle:** Supports new bookings, schedule lookups, rescheduling, and cancellations via phone verification.
- **Zero-Server Database:** Leverages Google Sheets as a lightweight, easy-to-manage backend database.

## ⚙️ Workflow Architecture
1. **Telegram Trigger:** Captures incoming user messages instantly.
2. **AI Booking Agent:** Understands user intent, enforces business hours, and maintains chat memory.
3. **Google Sheets Tools:** Executes live read, append, and update operations to manage appointments.

## 🛠️ Tech Stack
- **Automation Engine:** n8n
- **LLM:** Google Gemini Chat Model
- **Messaging Interface:** Telegram Bot API
- **Database:** Google Sheets API

## 🚀 Quick Setup
1. Import `appointment-booking-bot.json` into your **n8n** instance.
2. Create a Google Sheet with columns: `name`, `age`, `gender`, `mobile`, `time`, `status`.
3. Connect your **Telegram Bot**, **Google Gemini**, and **Google Sheets** credentials.
4. Activate the workflow and start chatting with your Telegram bot.

### 👨‍💻 Built By
**MD SHAHABUDDIN**  
*AI Automation & Custom AI Agent Specialist*  
[GitHub](https://github.com/shahabuddinmd) | [LinkedIn](https://www.linkedin.com/in/shahabuddin-md)
