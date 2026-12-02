# Fundamentals Library

One reader site for 10 interview-prep workbooks: Operating Systems, Networking, SQL, C#/.NET, C# Internals, System Design, Event-Driven & Distributed Systems, Security & DevOps, AI Engineering & RAG, and LLM Training.

- Search across all 135 topics, jump straight to a topic
- Quiz progress and "continue reading" are saved in your browser (localStorage)
- Plain static files: no build step

## Files

- `index.html` — the library and reader
- `library.json` — search index (topic titles, text and quiz answer keys)
- `books/*.html` — the workbooks

## Run locally

```
python -m http.server 8000
```

Then open http://localhost:8000. (Opening `index.html` straight from disk won't load `library.json`.)
