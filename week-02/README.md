
# Telegram AI Tutor Bot

## Project Overview
Telegram AI Tutor Bot is an AI-powered assistant built using n8n and Google Gemini.

The bot helps users answer questions and understand programming and Artificial Intelligence concepts through Telegram.

## Project Information
- **Bot Name:** Amani_ML_Tutor_Bot
- **Assistant Name:** Amani AI Assistant
- **Automation Platform:** n8n
- **AI Model:** Google Gemini
- **Messaging Platform:** Telegram

## Technologies Used
- n8n
- Docker Desktop
- Telegram Bot API
- Google Gemini
- Google AI Studio API

## Workflow Architecture

The workflow consists of three main nodes:

1. **Telegram Trigger:** Receives incoming messages.
2. **AI Agent:** Processes the user's message using Google Gemini.
3. **Telegram Send Message:** Sends the AI-generated response back to Telegram.

### Workflow Diagram

Telegram User  
↓  
Telegram Trigger  
↓  
AI Agent + Google Gemini  
↓  
Telegram Send Message  
↓  
Telegram User

## Features
- Answers user questions.
- Explains programming concepts.
- Provides basic AI and Machine Learning explanations.
- Supports Arabic and English.
- Responds in the user's language.

## Setup Requirements
1. Install Docker Desktop.
2. Set up n8n.
3. Create a Telegram bot using BotFather.
4. Obtain a Google Gemini API Key.
5. Configure Telegram and Google Gemini credentials in n8n.
6. Import the workflow JSON file.
7. Activate or publish the workflow.

## Security
API keys, Telegram Bot Tokens, and credentials must remain private.

Never upload secrets or personal credentials to GitHub.

## Project Status
The initial workflow has been created and tested successfully. Further testing and troubleshooting of the production Telegram trigger are ongoing.

## Author
Amani
