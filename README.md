# AI Agent Workflow with n8n

This project demonstrates how to build an AI-powered workflow that creates calendar events automatically. The goal was to explore how AI can be integrated into automation tools to handle repetitive tasks like scheduling.

---

## Project Overview
I built this workflow using n8n to connect different apps and services. The workflow takes a chat message as input, processes it with ChatGPT (OpenAI), and then uses Google Calendar to create an event.  

This project helped me:
* Learn how AI can be integrated into workflows.  
* Troubleshoot and debug automation issues.  
* Understand how to pass data between AI models and third-party tools.  

---

## Tools & Services
* **n8n**: Automation platform to connect apps.  
* **OpenAI (ChatGPT)**: AI chat model for interpreting user input.  
* **Google Calendar**: The tool used by the AI agent to create events.  

---

## How It Works
1. **Trigger Setup**  
   * The workflow starts with a trigger: On Chat Message.  
2. **AI Agent Node**  
   * ChatGPT processes the input (e.g., “Book me a meeting tomorrow at 6 PM”).  
   * AI agent parses and structures the data (time, title, etc.).  
3. **Google Calendar Integration**  
   * The AI output is passed to Google Calendar to create a new event.  

---

## Challenges & Fixes
* **Issue:** Events were created at the wrong time with no title.  
  * **Fix:** Updated JSON expressions for `Start Time`, `End Time`, and `Summary` to correctly take values from the AI.  

* **Issue:** Wrong date handling.  
  * **Fix:** Added system messages so the AI model knows today’s date and its role.  

After fixing these, the workflow successfully created events with the correct time, date, and title.

---

## Reflection
* Time spent: ~1.5 hours.  
* Hardest part: Understanding and configuring n8n’s many options.  
* Most rewarding: Seeing the workflow run smoothly and automate a task end-to-end.  

This project opened my eyes to the possibilities of combining AI + automation to handle routine tasks more efficiently.