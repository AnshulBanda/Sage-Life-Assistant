# Sage: Checkpoint

Living progress log. Update it at the end of each work session. The full plan is in `docs/DesignDocs/DESIGN-V1.md`.

**Last updated:** 2026-12-08
**Current phase:** Phase 0 (setup), not started
**Status:** design complete, no code written yet

---

## 1. What Sage is

A personal life-organization web app with a local AI assistant. You tell it things by text or voice, it turns them into structured data, shows a preview, and writes to the database after you confirm. Covers finances (accounts and buckets), wishlist with affordability, subscriptions, debts, to-dos, job applications, and reminders.

Core rule: **the LLM interprets, code decides.** All money math, validation and database writes are plain, tested Python.

---

## 2. Decisions made

### Scope
- In: finance (accounts, buckets, transfers, debts), wishlist and events, subscriptions, to-dos with subtasks, job applications, dashboard with charts, AI assistant with voice, reminders.
- Out for now: password management, watchlist, price scraping, statement import, data Q&A in chat, subscription usage analytics, multi-user, credit cards, multiple currencies.

### Stack
- Backend: Python, FastAPI
- Database: SQLite
- Frontend: React (Vite), minimal design with dark mode, usable on a phone
- LLM: Ollama, local; model chosen by the evaluation set
- Speech: Whisper (local), transcript confirmed before the LLM acts
- Reminders: Discord **webhook** (no bot) + APScheduler, running on the laptop for now
- Phone access: Tailscale (proposed)

### Money model
- Accounts (where money sits) and buckets (what it is for) are independent views.
- **Invariant:** sum of bucket balances = sum of account balances, checked after every write.
- Default split on income: 50% needs, 25% investments, 15% emergency, 10% guilt-free (editable).
- Unspent balances roll over in every bucket.
- Wishlist affordability is measured against the **investments** bucket (optionally guilt-free); the emergency bucket is never counted.
- **Overspend rule (guilt-free):** the expense is recorded in full, guilt-free goes to zero, the remainder is debited from the emergency bucket as a visible `overspend_cover` ledger entry, and guilt-free shows how much it was overspent. The user is warned.
- Transfers between own accounts are not expenses.
- Amounts stored as integer paise, never floats.
- Bucket balances come from an append-only ledger.

### Assistant behavior
- Every action needs a confirm click; one-click undo of the last action; every AI change logged with the original message.
- Ambiguous input gets a clarifying question, not a guess.
- Corrections in natural language ("that was 450, not 500").
- Write-only at first.
- Auto-updated `assistant_summary.md` (gitignored) gives the model context about recent habits.

### Reminders
- Lead times: 3 days, 1 day, 12 hours, 6 hours, 3 hours, 1 hour before any dated item.
- Single `send_notification(message)` function, so another channel (such as email) or an always-on host can be added later.
- Reminders missed while the laptop was off are sent as "missed" on startup.
- Messages avoid sensitive details.

### Job module
- Replaces the old standalone tracker and its Notion workspace.
- Reuse from Job-Listing-Tracker: Pydantic schema approach, Ollama parsing pattern, Gmail read-only ingestion.
- Manual tracker first, Gmail date extraction later, resume matching optional and late.

### Repo and process
- Public repo; private data stays local via `.gitignore` and `.env` (set up before the first commit).
- Commit messages: one short line.
- Code is typed by hand; the assistant explains, shows shapes and short skeletons, and reviews.
- Genuine design decisions are discussed before implementing.
- **GitHub Actions** will be added after Phase 1 (pytest first, then lint and frontend build). The personal access token does not get workflow permission until then; use a fine-grained token limited to this repo when needed.

---

## 3. Phase plan (rough, about 10 hours per week)

| Phase | Scope | Status |
|---|---|---|
| 0 | Repo, venv, `.gitignore`, `.env`, FastAPI hello world, SQLite connection | Next |
| 1 | Money core: accounts, buckets, categories, income split, expenses, transfers, ledger, invariant check, tests | Not started |
| 2 | React shell and finance tabs | Not started |
| 3 | Wishlist and affordability | Not started |
| 4 | Subscriptions and debts | Not started |
| 5 | LLM layer, confirm flow, audit log, undo, evaluation set, model comparison | Not started |
| 6 | Voice input | Not started |
| 7 | Reminders and Discord webhook | Not started |
| 8 | To-dos | Not started |
| 9 | Job module and Gmail migration | Not started |
| 10 | Charts, CSV export, backups, mobile polish, README and demo | Not started |

---

## 4. Phase 0 checklist

- [x] GitHub repo created
- [x] `docs/` folder with design doc and checkpoint
- [x] `.gitignore` created
- [ ] `.gitignore` checked: `.env`, `*.db`, `*.sqlite3`, `venv/`, `__pycache__/`, `exports/`, `backups/`, `assistant_summary.md`
- [ ] Design doc and checkpoint committed and pushed
- [ ] README has name, one-paragraph description, status line, link to design doc
- [ ] Virtual environment created, dependencies listed in `requirements.txt`
- [ ] FastAPI hello-world route running locally
- [ ] SQLite connection opens and closes cleanly (test database, not real data)
- [ ] First test written and passing with `pytest`

---

## 5. Open questions

1. Does the overspend rule also apply to needs and investments? Is the emergency bucket refilled afterwards, and how? What if emergency is also short?
2. Expense categories: confirm the starter list (food, transport, rent, subscriptions, entertainment, shopping) and the category-to-bucket mapping.
3. Resume matching: part of the job module or dropped?
4. Reminder hosting: when and where to move to an always-on host.
5. Gmail extraction: which sender addresses and email types first.
6. Recurring tasks: version 1 or later?
7. Which small Ollama models to shortlist (hardware: 16GB RAM, 4GB VRAM GPU).
8. Authentication method for the app login.

---

## 6. Known limitations and risks

- Reminders only fire while the laptop is on (until an always-on host is chosen).
- The LLM evaluation cannot run in GitHub Actions (no local models); it stays a local script.
- A 4GB VRAM GPU limits model size; 3-4B parameter models should fit, 8B models will be slower.
- The repo is public: anything committed stays in git history, so the ignore rules must be in place first.

---

## 7. Next step

Finish the Phase 0 checklist, then begin Phase 1 with the database schema, written table by table: `accounts`, `buckets`, `categories`, then the ledger.

---

## 8. Resuming in a new session

Give the assistant this file and `DESIGN-V1.md`, and say which phase and step you are on. Keep this file updated so a fresh session can continue without re-deriving earlier decisions.