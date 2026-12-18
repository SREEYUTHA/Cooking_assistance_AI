# AI-Powered Cooking Assistant

An AI-powered cooking assistant built with **Python, Google ADK, Gemini, and Streamlit**. The application helps users with cooking-related questions, recipe ideas, ingredients, food preparation, and step-by-step cooking guidance.

## Overview

The goal of this project is to develop an interactive AI cooking platform that goes beyond a traditional chatbot by helping users throughout their cooking journey — from discovering recipes to preparing meals.

## Tech Stack

- **Programming Language:** Python
- **AI Framework:** Google Agent Development Kit (ADK)
- **LLM:** Google Gemini
- **Frontend:** Streamlit
- **Environment Management:** Python dotenv

## Current Features

- AI-powered conversational cooking assistance.
- Cooking-focused agent instructions.
- Recipe suggestions and cooking guidance.
- Ingredient recommendations and substitutions.
- Interactive chat interface.
- Conversation history using Streamlit session state.

## Planned Enhancements

- Input and output guardrails.
- Agent tool calling and orchestration.
- Recipe scaling and nutrition tools.
- Automated shopping-list generation.
- Interactive step-by-step cooking mode.
- Cooking session management and timers.
- API rate limiting and error handling.
- Agent evaluation and observability.

## Project Structure

```text
cooking-assistant/
│
├── app.py
├── agent.py
├── main.py
├── images/
│   └── kitchen.jpg
├── requirements.txt
├── .env
└── README.md
```

## Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/SREEYUTHA/Cooking_assistance_AI.git
cd Cooking_assistance_AI
```

**2. Create a virtual environment**

```bash
python -m venv venv
```

Activate it:

```bash
# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Configure environment variables**

Create a `.env` file and add your Google API key:

```env
GOOGLE_API_KEY=your_google_api_key
```

Never commit your API key to GitHub.

**5. Run the application**

```bash
streamlit run app.py
```

## Future Vision

The long-term vision is to transform this application into an interactive AI cooking platform with specialized tools, guided cooking workflows, personalized assistance, and reliable agent orchestration.

## Author

**Sreeyutha Naravaram**

[GitHub](https://github.com/SREEYUTHA)
