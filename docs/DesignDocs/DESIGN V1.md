# Sage: Design Document

Status: draft v1 (design phase, no code yet)

Sage is a personal life-organization app with a local AI assistant. You tell it things in plain text or by voice ("spent 200 on food", "add a PS5 to my wishlist"), it turns them into structured data, shows you what it understood, and updates the database once you confirm.

---

## 1. Goals and non-goals

### Goals
1. A tool used almost daily to keep spending, plans, deadlines and applications in order.
2. A learning vehicle: write the Python and React code by hand, understand every layer, and build real AI engineering skills (structured extraction, local LLMs, evaluation).
3. A portfolio project that shows practical, full-stack, end-to-end work with several tools.

### Non-goals (version 1)
- Password management (use a dedicated password manager)
- Watchlist for anime, movies, series (revisit later)
- Automatic price tracking or scraping
- Importing bank/UPI statements
- Answering questions about data in chat ("how much did I spend on food?"); the assistant is write-only at first
- Subscription usage analytics
- Multi-user support, multiple currencies, credit cards
- Concert discovery (events are entered by hand with a link)

---

## 2. Users and constraints

- Single user, INR only, English only.
- Runs on a laptop (Windows, 16GB RAM, 4GB VRAM GPU); reachable from a phone.
- Budget of roughly 10 hours per week of development time.
- Privacy first: financial data and the LLM stay local. The repo is public, so private data never goes in it.

---

## 3. Tech stack

| Layer | Choice | Notes |
|---|---|---|
| Backend | Python, FastAPI | Pydantic models double as LLM output schemas |
| Database | SQLite | One file, relational, easy to back up and analyze with pandas |
| Frontend | React (Vite) | Minimal design, light and dark mode, works on a phone-sized screen |
| LLM | Ollama, local | Model chosen by the evaluation set (see section 8) |
| Speech | Whisper (faster-whisper) | Small or base model, browser audio is transcribed locally |
| Reminders | Discord webhook (plain HTTP POST) + APScheduler | No bot needed; scheduler runs on the laptop for now |
| Email | Gmail API, read-only | Migrated from the existing Job-Listing-Tracker, later phase |
| Phone access | Tailscale (proposed) | Reach the laptop without exposing it to the internet |

---

## 4. Architecture

```
 Browser (React)  <--HTTP-->  FastAPI backend  <-->  SQLite
   chat box, mic                 |   |   |
   dashboard tabs                |   |   +--> Scheduler --> send_notification() --> Discord webhook
                                 |   +------> Ollama (extraction)
                                 +----------> Whisper (speech to text)
```

Core principle: **the LLM interprets, code decides.** The model turns text into structured proposals. All validation, arithmetic, bucket splits, affordability checks and database writes are ordinary, testable Python. The model never does money math.

---

## 5. The money model

### 5.1 Two independent views
- **Accounts** are where money physically sits (two bank accounts, UPI, cash).
- **Buckets** are what money is for (needs, investments, emergency, guilt-free).
- The two views are independent, but they must always agree.

**Invariant:** sum of all bucket balances = sum of all account balances. A check runs after every write and in tests. If it ever fails, something is wrong.

### 5.2 Buckets and the income split
Default split (editable in settings):

| Bucket | Share | Used for |
|---|---|---|
| Needs | 50% | Rent, subscriptions, other requirements |
| Investments | 25% | Money set aside for future purchases (wishlist items). Not stock holdings |
| Emergency | 15% | Medical and other emergencies |
| Guilt-free | 10% | Food, entertainment, everyday spending |

When income is logged, the app computes the split, shows a summary, and applies it only after confirmation. Rounding remainders go to a fixed bucket so the parts always sum to the total.

### 5.3 Expense routing
Each category maps to a bucket:
- food, entertainment, shopping -> guilt-free
- rent, subscriptions, transport (proposed default) -> needs
- wishlist purchases -> investments
- emergencies -> emergency

The mapping lives in a table and is editable. The LLM proposes a category; the mapping decides the bucket.

### 5.4 Rollover
Every bucket carries its unspent balance into the next month. Balances are cumulative.

### 5.5 Overspend rule (guilt-free)
When a guilt-free expense exceeds the bucket balance:
1. The expense is recorded in full.
2. Guilt-free is debited down to zero.
3. The remainder is debited from the **emergency** bucket, as a visible ledger entry (type `overspend_cover`), so the emergency view shows that you dipped into it.
4. The guilt-free bucket displays a line showing how much it was overspent this month.
5. The user is warned.

The invariant holds because every rupee is debited from exactly one bucket.

Open questions: does the same rule apply to needs and investments? Should the emergency bucket be refilled from the next income, and how? What if emergency is also insufficient (show negative with a strong warning)?

### 5.6 Transfers
Moving money between your own accounts is a **transfer**, never an expense. It changes account balances only; bucket balances do not change.

### 5.7 Debts
Money owed to you, and by you, tracked separately from expenses. Splitting a bill is done by you; the app records what each person owes. Partial repayments are supported. A repayment moves money into or out of an account (and is linked to a transaction).

### 5.8 Money representation
Store amounts as **integers in paise** (or use Decimal). Never floats.

### 5.9 Append-only ledger
Bucket balances are derived from an append-only `bucket_ledger` table, not a mutable balance column. This makes undo, auditing and the invariant check straightforward.

---

## 6. Data model (draft)

All tables have `id`, `created_at`. Amounts in paise.

| Table | Key columns |
|---|---|
| `accounts` | name, type (bank/upi/cash), opening_balance |
| `buckets` | name, share_percent, is_active |
| `categories` | name, default_bucket_id |
| `income_events` | account_id, amount, source, received_on, note |
| `transactions` | account_id, category_id, amount, merchant, spent_on, note, ai_action_id |
| `transfers` | from_account_id, to_account_id, amount, on_date |
| `bucket_ledger` | bucket_id, amount (+/-), entry_type (income_split, expense, overspend_cover, wishlist_purchase, adjustment), ref_table, ref_id, on_date |
| `debts` | person, direction (owed_to_me / i_owe), amount, reason, incurred_on, settled |
| `debt_payments` | debt_id, amount, paid_on, account_id |
| `wishlist_items` | name, type, price, priority, link, notes, status, target_date, sale_date, event_date, funded_amount |
| `subscriptions` | name, cost, billing_cycle, next_renewal, category_id, shared, active |
| `tasks` | title, notes, due_at, priority, status, parent_id (subtasks), recurrence (nullable), linked_item_type, linked_item_id |
| `applications` | company, role, stage, deadline, link, source, notes |
| `application_events` | application_id, kind (OA, interview, deadline), starts_at, notes |
| `reminders` | target_type, target_id, fire_at, lead_label, sent_at, status |
| `ai_actions` | raw_text, source (text/voice), proposed_json, status (proposed/confirmed/rejected/undone), applied_refs, created_at, undone_at |
| `settings` | key, value (split percentages, reminder lead times, flags) |

Application stages: applied -> online assessment -> interview rounds -> offer (or rejected).

---

## 7. Features

### 7.1 Wishlist and affordability
- Items: name, type (gadget, furniture, clothing, concert, restaurant, etc.), price, priority, link, notes, status. Events also have a **ticket sale date** and an **event date**.
- Concerts are wishlist items with dates; the user enters them and links by hand.
- **Affordability** is computed in code against the **investments** bucket. A setting can optionally include guilt-free money. The emergency bucket is never counted.
- **Ranking:** by priority, date urgency, and cost, as sortable views. The final decision is the user's.
- **Suggested monthly saving** per item: `(price - funded_amount) / months_until_target_date`, shown next to the item, flagged when it exceeds what is realistic.
- **Sale warning:** a reminder fires before a ticket sale date, stating how much is still short.

### 7.2 Subscriptions
Name, cost, billing cycle, next renewal, category, shared flag. Renewal reminders go through the same reminder system. Usage analytics are deferred.

### 7.3 To-dos
General life tasks and finance-related tasks. Due dates, priorities, subtasks. Recurring tasks are optional (maybe later). Tasks can link to a wishlist item or application. Due dates feed reminders.

### 7.4 Job applications
Migrated from the existing Job-Listing-Tracker (see section 11). Stages, deadlines, test and interview dates, reminders. The separate Notion workspace is retired in favor of this app.

### 7.5 Reminders
Lead times, applied to every dated item: **3 days, 1 day, 12 hours, 6 hours, 3 hours, 1 hour** before. Delivered through a **Discord webhook** into a channel of a private server. There is no bot: the code sends an HTTP POST to the webhook URL and the message appears on the phone. A single `send_notification(message)` function wraps the delivery, so another channel (such as email) or a different host can be added later without touching the rest of the app.
- Each reminder is a row in `reminders` with a `fire_at` time.
- Version 1 runs on the laptop. On startup, the scheduler looks for reminders whose time passed while it was off and sends them as "missed" instead of dropping them.
- Messages avoid sensitive details (no balances or amounts beyond what is needed).
- Future: move the scheduler and bot to a free or cheap always-on host. Keep reminders a separate module so this is easy.

### 7.6 Dashboard
Tabs in a side or top navigation: monthly spending, bucket balances, account balances, upcoming dates, wishlist progress, to-dos, applications, debts.
Charts: bar chart of monthly expenditure, pie chart of bucket balances. Minimal design with dark mode. One-click **CSV export**.

---

## 8. The AI assistant

### 8.1 Interaction flow
```
text or voice -> (Whisper -> transcript -> user confirms text)
  -> LLM proposes one or more tool calls (structured)
  -> backend validates with Pydantic, runs checks
  -> UI shows a preview ("3 expenses, total Rs 1,949")
  -> user clicks Confirm  -> backend writes in one transaction + logs ai_action
  -> user can Undo the last action
```
- **Every action needs a confirm click.**
- **Ambiguity:** if required information is missing ("spent 500 yesterday"), the assistant asks a clarifying question rather than guessing.
- **Corrections** are natural language ("that was 450, not 500", "the subscription cost was X"); the assistant identifies the target entry from recent entries and proposes an update.
- **Undo:** one click reverses the last confirmed action using the `ai_actions` record and ledger entries.
- **Audit:** every AI-made change is stored with the original message, the proposed JSON and what was written.

### 8.2 Tools the model can call (draft)
`log_expense`, `log_income`, `log_transfer`, `add_wishlist_item`, `update_wishlist_item`, `add_subscription`, `update_subscription`, `add_task`, `add_debt`, `record_debt_payment`, `add_application`, `update_application_stage`, `correct_entry`, `ask_clarification`.

Each tool has a Pydantic schema that is also the output contract for the model.

### 8.3 Context memory
A summary file (`assistant_summary.md`, **gitignored**) is regenerated periodically with recent habits and changes (for example, last month's totals, wishlist items struck off). It is passed to the model as context. It is never committed.

### 8.4 Model selection and evaluation
Hardware: 4GB VRAM, 16GB RAM. Models around 3-4B parameters should fit in VRAM; the 8B model the tracker already uses will partly run on CPU and be slower.

Plan:
1. Build a test set of 30-50 example sentences with hand-written expected structured output (use made-up amounts, not real ones).
2. A script runs each model against the set and reports field-level and whole-record accuracy.
3. Compare 2-3 small models with `llama3.1:8b` as the baseline. Rerun the set whenever the prompt changes.
4. Record scores in the repo; this is the evidence for the portfolio.

### 8.5 Voice
Browser records audio -> backend transcribes with Whisper locally -> transcript is shown for correction -> only then sent to the LLM. This guards against misheard numbers.

---

## 9. Security and privacy

- All data and models run locally; nothing financial goes to a third-party API.
- Login on the app, even for one user, since the phone connects over the network.
- Reach the app from the phone via Tailscale, not the public internet.
- Secrets (Discord webhook URL, Gmail credentials) live in `.env` or ignored files. Anyone with the webhook URL can post to the channel, so it is never committed.
- Automatic regular backups of the SQLite file, plus one-click CSV export.
- Reminder messages kept free of sensitive detail.

### Repo hygiene (the repo is public)
Create `.gitignore` **before the first commit**. Ignore at least:
- the SQLite database and any backups
- `.env`, Discord webhook URL, Gmail `credentials.json` and `token.json`
- CSV exports
- `assistant_summary.md`
- downloaded email data, resumes, personal preference files
- Ollama or Whisper model files

Anything committed once remains in git history, so ignore first. Commit messages: single short line.

---

## 10. Build phases

Rough estimates assume about 10 hours per week. Each phase ends with something working.

| Phase | Scope | Rough time |
|---|---|---|
| 0 | Repo, venv, `.gitignore`, `.env`, FastAPI hello world, SQLite connection | 1 week |
| 1 | Money core: accounts, buckets, categories, income split, expenses, transfers, ledger, invariant check, unit tests | 2 weeks |
| 2 | React shell: navigation, forms, finance tabs, light/dark | 2 weeks |
| 3 | Wishlist and affordability, saving suggestions | 1-2 weeks |
| 4 | Subscriptions and debts | 1 week |
| 5 | LLM layer: Ollama, tools, preview/confirm, audit log, undo, evaluation set, model comparison | 2-3 weeks |
| 6 | Voice input with Whisper and transcript confirmation | 1 week |
| 7 | Reminders: scheduler, `send_notification()`, Discord webhook, lead times, catch-up on startup | 1 week |
| 8 | To-dos with subtasks, due dates, priorities, links | 1 week |
| 9 | Job module: manual tracker first, then Gmail date extraction migrated from the old project | 2 weeks |
| 10 | Charts, CSV export, backups, mobile polish, README and demo | 1-2 weeks |

The manual versions of each module come first, so the AI becomes a convenient input layer on top of something that already works.

---

## 11. Migration from Job-Listing-Tracker

Keep and reuse:
- Pydantic schema approach and local Ollama parsing pattern
- Gmail read-only OAuth, pagination, retry and rerun-skip ingestion (verified in the old project)
- Job and calendar structures as the basis for `applications` and `application_events`

Replace:
- Notion databases and sync -> SQLite tables and this app's UI

Defer or decide:
- Resume parsing and fit-score matching (separate scope; optional late phase)
- Extraction of test and interview dates from emails into `application_events` and reminders

---

## 12. Working agreement

- The code is written by hand to build skill. Claude explains concepts, shows shapes or short skeletons, gives hints and reviews, rather than supplying finished files.
- Build in small steps with understanding at each step.
- Genuine design decisions are flagged and agreed before implementing.

---

## 13. Open questions

1. Overspend rule: does it apply to needs and investments as well? Is the emergency bucket refilled, and how? What happens if emergency is also short?
2. Expense categories: confirm the starter list (food, transport, rent, subscriptions, entertainment, shopping) and the category-to-bucket mapping.
3. Resume matching: part of the job module, or dropped?
4. Reminder hosting: when and where to move the scheduler to an always-on host. Optional later: email as a second channel behind `send_notification()`.
5. Gmail extraction: which sender addresses and email types to support first.
6. Recurring tasks: needed in version 1 or later?
7. Which small Ollama models to shortlist for the comparison.
8. Authentication method for the app login.
