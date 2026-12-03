# AI-Powered News Briefing System

An AI-powered news aggregation and summarization application built using **Python, Streamlit, NewsAPI, and Ollama (Llama 3.2)**. The application allows users to search for specific topics, retrieve recent news articles, and generate concise, structured briefings using a locally running Large Language Model (LLM).

The system extracts article content using Trafilatura and analyzes multiple sources to identify key themes, important developments, disagreements between reports, and unresolved questions. Each factual statement in the generated briefing is linked to its corresponding source ID, ensuring transparency, traceability, and source-grounded summarization.

### Key Features
- **Topic-Based News Search:** Retrieve relevant news articles based on user-defined topics.
- **Customizable Coverage:** Configure the news coverage period (1–7 days) and the number of articles to analyze.
- **Article Extraction:** Extract full article content using Trafilatura, with fallback support for descriptions and headlines.
- **Local AI Summarization:** Generate intelligent news briefings using Ollama and the Llama 3.2 model.
- **Multi-Source Analysis:** Identify key themes, reported developments, conflicting information, and unknowns across multiple articles.
- **Source Attribution:** Associate factual claims with source IDs and provide direct links to original reporting.
- **Privacy-Focused Processing:** Run AI summarization locally on your machine rather than relying on a cloud-based LLM API.
- **Modern UI:** Interactive Streamlit interface with a custom dark theme and responsive styling.

### Technology Stack
- **Programming Language:** Python
- **Frontend:** Streamlit
- **News Aggregation:** NewsAPI
- **Large Language Model:** Llama 3.2
- **Local LLM Runtime:** Ollama
- **Web Content Extraction:** Trafilatura
- **HTTP Requests:** Requests
- **Configuration Management:** Python dotenv

### Project Objective
To simplify news consumption by transforming multiple news articles into a single, structured, easy-to-understand briefing while maintaining source transparency, preserving uncertainty, and reducing dependence on cloud-based AI services.
