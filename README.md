# KORTEX

**Your team's chat, with AI agents inside.**

KORTEX is a workspace for companies. Your team talks in channels, and each channel has AI agents that know its files. They answer questions and show the source, turn a conversation into tasks, and write the daily report. They only draft. A person always decides.

**[Open KORTEX](https://kortex.knetra.live)** &nbsp;|&nbsp; **[Read the docs](https://kortex.knetra.live/docs)** &nbsp;|&nbsp; **[Watch the full video](media/kortex-demo.mp4)**

[![KORTEX demo: a team chats, asks an agent, gets an answer with its source, and approves a task plan](media/kortex-demo.gif)](media/kortex-demo.mp4)

*A preview at double speed. Click it for the full video (1 minute). It shows the real app with a sample company. The AI's answers were prepared for the recording.*

## Why KORTEX?

In most teams the knowledge is in files, the decisions are in chat, and the tasks are in somebody's head. Every evening someone has to ask everybody: "What's the status?"

KORTEX puts all of it in one place:

| Without KORTEX | With KORTEX |
|---|---|
| "Where's the leave policy?" asked again and again | Ask `@agent`. You get the answer and the page it came from |
| A long discussion, and nobody writes down who does what | An agent drafts tasks with names and dates. You approve them |
| Calling everyone in the evening for updates | KORTEX asks each person and drafts the report |
| AI tools in ten browser tabs, each with your company's data | One AI account, chosen by you, with a monthly limit |

## What it does

### Answers with a source

Upload PDF, Word, Markdown or text files to a channel. Ask in plain words. The answer shows the file and the page. If the files don't have the answer, the agent says so and doesn't guess.

![An agent answers a question about leave and shows the page of the handbook](images/answer.webp)

### Turns a goal into tasks

Write what you want to reach. The agent drafts the tasks for the right people. Nobody gets anything until a channel admin approves.

![Four drafted tasks with people and dates, waiting for approval](images/plan.webp)

### Speak your tasks, in your own language

Say who should do what, in English or one of eight Indian languages, such as Telugu, Hindi or Tamil. You check the tasks before anyone gets them.

![Giving out work by voice in Telugu](images/speak.webp)

### Asks for progress and writes the report

In the evening everyone tells KORTEX how their tasks are going, with one click. In the morning a report is ready. The numbers come from the database. The AI only writes the introduction.

![A drafted report, waiting for approval](images/report.webp)

### Shows the owner what needs attention

One page: what's stuck, late, due and done in the whole company.

![The Today page with stuck, late, due and finished tasks](images/today.webp)

### Works on your phone

Install it from the browser, on Android and iPhone. Notifications arrive when KORTEX is closed.

![KORTEX on a phone](images/phone.webp)

### And more

- **A team of agents:** Docs, HR, Web, Team, Review, Coding, Tasks and n8n. KORTEX picks the right one.
- **n8n automations:** describe a routine, and get a workflow file to import into n8n.
- **Your own AI account:** OpenAI, Google Gemini, Anthropic or OpenRouter. You pay the provider directly.
- **One account, many companies:** for accountants, freelancers and owners with two businesses.
- **Direct messages:** only the two people in the chat can open them. The company's owner can't.

## How it's built

```mermaid
flowchart TB
    U([Browser or phone]) -->|HTTPS, WebSocket| C[Caddy]
    C --> W[React app]
    C --> A[FastAPI]
    A --> P[(PostgreSQL<br/>data, jobs, vectors)]
    A <--> R[(Redis<br/>live messages, limits)]
    P -->|jobs| K[Worker]
    K --> G[LangGraph agents]
    G --> M{{AI provider}}
    K --> F[(Files)]
    K -->|live updates| R
```

**What happens when you ask an agent**

```mermaid
sequenceDiagram
    actor You
    participant API
    participant DB as PostgreSQL
    participant Worker
    participant AI as AI provider
    You->>API: @agent how much leave do interns get?
    API->>DB: save the message and a job, together
    Worker->>DB: take the job
    Worker->>DB: search the files, with your permissions
    Worker->>AI: question and the best passages
    AI-->>You: the answer appears while it's written
    Worker->>Worker: is there a real source for it?
    Worker->>DB: save the answer with its sources
```

| Part | Technology |
|---|---|
| Backend | Python 3.12, FastAPI, async SQLAlchemy, Pydantic, Alembic |
| Data | PostgreSQL 16 with row-level security and pgvector, Redis |
| AI | LangGraph, hybrid search (full text and vectors, merged by rank), checked sources |
| Frontend | React, TypeScript, Vite, installable as an app (PWA), Web Push |
| Running it | Docker Compose, Caddy, AWS EC2, GitHub Actions |
| Tests | More than 420, including tests where one company tries to break into another |

### Decisions behind it

- **Companies are separated by the database itself.** PostgreSQL's row-level security filters every query, so a forgotten `WHERE` in the code can't show another company's data.
- **Agents have no rights of their own.** An agent sees only what the person who asked may see.
- **Agents draft, people decide.** Tasks, reports and workflows need a yes.
- **Message and job are saved together.** The job queue lives in PostgreSQL, so a question can't get lost between two systems.
- **Text in files is data, never an instruction.** That limits what a manipulated document can do.

## Status

KORTEX is a live prototype, built step by step since December 2026.

- New workspaces start in test mode with free AI models, which may keep what they're sent. **Connect your own AI account before you add real company files.**
- File search on the live site currently matches words. Search by meaning is built and will be switched on later.

## About this repository

This is the public home of KORTEX: what it is, how it looks and how it works. The source code is private.

Want to try it with your team, or have a question? [Create a workspace](https://kortex.knetra.live) or [open an issue](../../issues).

Built by [Karthikeya](https://github.com/karthikeya-kompella). A [KNETRA](https://knetra.live) product.

© 2026 KNETRA. All rights reserved.
