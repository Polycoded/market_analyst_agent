# Autonomous Market Analyst (CrewAI)

A Jupyter notebook project that builds a simple multi-agent “market analyst” workflow using **CrewAI** agents and tasks: a Market Researcher gathers current AI-industry trends using Serper web search, and a Content Writer converts the findings into a blog post. [file:1]

## What’s inside
- Multi-agent setup using `Agent`, `Task`, `Crew`, and `Process.sequential`. [file:1]
- Web search tool via `SerperDevTool` (Serper) for the researcher. [file:1]
- Gemini model configured through CrewAI’s `LLM` (example used: `gemini/gemini-2.5-flash`). [file:1]
- End-to-end run that kicks off the crew with `marketing_crew.kickoff()` and returns the generated output. [file:1]

## Requirements
- Python 3.x (recommended: 3.10+)
- API keys:
  - `GOOGLE_API_KEY` (for Gemini LLM) [file:1]
  - `SERPER_API_KEY` (for Serper search) [file:1]

## Installation
Install the core packages used by the notebook:
```bash
pip install -U crewai crewai-tools langchain-google-genai
