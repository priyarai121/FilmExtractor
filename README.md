# FilmExtractor - Movie Information Extractor

FilmExtractor is a Python-based GenAI project that extracts structured movie information from a paragraph using:

- LangChain
- Mistral AI
- Pydantic
- Prompt Engineering

The application takes a movie description as input and converts it into structured JSON-like data.

---

# Features

- Extracts:
  - Movie Title
  - Release Year
  - Genre
  - Director
  - Cast
  - Rating
  - Summary

- Uses Pydantic for structured output validation
- Uses LangChain Prompt Templates
- Uses Mistral AI LLM

---

# Project Structure

```bash
FilmExtractor/
│
├── core.py
├── .env
└── README.md
