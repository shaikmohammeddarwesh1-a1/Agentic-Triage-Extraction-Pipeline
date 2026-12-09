# Agentic Triage and Extraction Pipeline
AI-assisted learning prototype inspired by [course agent lessons](https://github.com/perryvegehan/padho_with_pratyush_Ai_Enginner/tree/main/week4/restproject). Independently generated starter.

Classifies support requests with Pydantic-validated structured output, routes to specialist prompts through LangGraph and generates a proposed response. No actual external support actions occur. ReAct tools, Ollama fallback and resume scoring are planned.

## Run
Python 3.11+, install requirements, set GROQ_API_KEY, run `python main.py "I was charged twice"`. Not yet end-to-end tested.
