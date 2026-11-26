# Blog Writing Agent (BWA)

A LangGraph-based agent that takes a topic and writes a full technical blog post in Markdown.
It plans the outline, optionally researches the web, writes each section, and merges everything into one article.

## Features

- **Router:** decides whether the topic needs web research.
- **Research:** searches the web with Tavily and collects evidence (title, URL, date, snippet).
- **Planner:** builds a structured outline with sections, goals and word targets.
- **Writer:** writes each section with Groq (`openai/gpt-oss-20b`), citing only URLs from the evidence list.
- **Image planner (optional):** proposes images and places them, if a Gemini key is set.
- **Streamlit UI:** tabs for Plan, Evidence, Markdown Preview, Images and Logs, plus a list of past blogs.

## UI Preview

![Blog Writing Agent UI](docs/blog-writing-agent-ui.png)

## Requirements

- Python 3.10 or newer
- A Groq API key (free tier works)
- A Tavily API key (free tier works)
- Optional: a Google Gemini API key for image generation

## Setup (Windows PowerShell)

Create a virtual environment in the project folder:

```powershell
python -m venv venv
```

Activate it:

```powershell
venv\Scripts\Activate.ps1
```

Install the packages:

```powershell
python -m pip install -r requirements.txt
```

## Environment variables

Create a `.env` file in the project folder. Never commit this file.

```env
GROQ_API_KEY=your_groq_key
TAVILY_API_KEY=your_tavily_key
GOOGLE_API_KEY=optional_gemini_key
```

## Run the app

```powershell
python -m streamlit run bwa_frontend.py
```

Open `http://localhost:8501`, type a topic, and click **Generate Blog**.

## Known limits (free tier)

- Groq free tier allows about 8,000 tokens per minute. The writer runs one section at a time with a short pause, so a long blog takes several minutes.
- If the topic needs research, keep the number of sections small to reduce token use.
- Without a Gemini key, the blog is generated without images.

## Project files

| File | Purpose |
|---|---|
| `bwa_backend.py` | The LangGraph graph: router, research, planner, writer, image steps |
| `bwa_frontend.py` | The Streamlit UI |
| `requirements.txt` | Python packages |

## Do not commit

- `.env`
- `venv/`
- `output/` and `images/`

## License

Add your license here.
