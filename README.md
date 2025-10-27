# LLM Chatbot – Flask + LangChain + Google Gemini + SQLite

<p align="center"> <i>A minimal, production-oriented web chatbot demonstrating LLM integration, prompt engineering, and multi-session chat persistence. Built with Flask, LangChain (Google Gemini), and SQLite.</i> </p>

![LLM ChatBot Screenshot](static/llm_screenshot.png)

---
## 📋 Table of Contents
- [📖 About The Project](#about-the-project)
- [✨ Features](#features)
- [📂 Project Structure](#project-structure)
- [🛠️ Technologies Used](#technologies-used)
- [⚙️ Installation](#installation)
- [✉️ Contact](#contact)

## About The Project
This project implements a browser-based chatbot backed by a modern LLM. It showcases:
- LLM integration via LangChain’s ChatGoogleGenerativeAI (Gemini 2.5 Flash)
- Clean service architecture (web routing, prompt orchestration, persistence)
- Multi-chat sessions persisted in SQLite
- A simple UI (Jinja2 + CSS Flexbox) that’s easy to extend to AJAX/streaming/RAG

## Features
- Multiple chat rooms (create/view), each with chronological user/AI messages
- Server-side prompting with safety and style constraints
- SQLite persistence with simple relational schema
- Ready for RAG and vector DB add-ons

## Project Structure
```
├─ app.py               # Flask app, routes, LLM call, DB logic
├─ templates/
│  └─ index.html        # UI ChatBot (sidebar + chat window)
├─ requirements.txt     # libraries
├─ README.md            # about this project
└─ chatbot.db           # auto create firstime run this project
```

## Technologies Used
- Backend: Python 3.10+, Flask
- LLM: LangChain + Google Generative AI (Gemini 2.5 Flash)
- DB: SQLite (chatbot.db file)
- Templating: Jinja2
- Env: python-dotenv

## Installation
1. **Clone the repository:**
   ```sh
   git clone https://github.com/AreedaTJN/building-chatbot-using-langchain.git
   
   ```
2. **Install the required packages:**
   ```sh
   pip install -r requirements.txt
   ```
3. **Run the Flask application:**
   ```sh
   python app.py
   ```
   
## Contact
Areeda Thingjana  
📧 Email: [areeda.th@gmail.com](mailto:areeda.th@gmail.com)  
💻 GitHub: [AreedaTJN](https://github.com/AreedaTJN)  
🔗 LinkedIn: [Areeda Thingjana](https://www.linkedin.com/in/areeda-thingjana-89a115337/)
