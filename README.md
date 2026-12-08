# Sage

Sage is a personal life-organization app with a local AI assistant. You tell it things in plain text or by voice ("spent 200 on food", "add a PS5 to my wishlist"), it turns them into structured data, shows you what it understood, and updates the database once you confirm.

It is a single-user app that runs on my own laptop and covers finances (accounts and spending buckets), a wishlist with affordability checks, subscriptions, debts, to-dos, job applications, and reminders.

**Status:** design complete, setup in progress. No application code yet.

## Core idea

The LLM interprets, code decides. The model only turns text into structured proposals. All validation, money math and database writes are plain, tested Python, and every AI action needs a confirm click.

## Planned stack

- Backend: Python, FastAPI
- Database: SQLite
- Frontend: React (Vite)
- LLM: Ollama, running locally
- Speech: Whisper, running locally
- Reminders: Discord webhook

All financial data and models stay on the local machine.

## Docs

- [Design document](docs/DesignDocs/DESIGN-V1.md): goals, money model, data model, assistant design, and build phases

## About this repo

This is also a learning project: the code is written by hand to build full-stack and AI engineering skills. Private data (databases, `.env`, credentials) is kept out of the repo via `.gitignore`.