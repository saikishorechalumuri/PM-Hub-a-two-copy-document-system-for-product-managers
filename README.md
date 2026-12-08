# PM Hub: a two-copy document system for product managers

Write in Claude Docs, track in Trello, keep a local copy on your own drive. All three use the same 12 categories.

![PM Hub flowchart](pm-hub-flowchart.png)

> **Status:** setup built and tried with two study documents (Trello card, index, local copy). The daily planner (`end day`) and `sync` have not been tested yet.

## The problem

Product managers produce PRDs, research notes, roadmaps, budgets, metrics and meeting notes. They often end up scattered:

- You can't find the latest version.
- Files are named differently every time.
- Study notes get mixed with real product documents.
- Everything lives in one place, so you depend on that one place.

## The solution

One filing system, three views:

| Layer | Tool | Holds |
|---|---|---|
| Write | Claude Docs | The main copy of each document |
| Track | Trello board "PM Hub" | One card per document: summary, link, status |
| Keep | Local folder | A Markdown copy of each document |

```mermaid
flowchart LR
    A[Write in Claude Docs] --> B{Save?}
    B -- yes --> C[Trello card]
    B -- yes --> D[Index update]
    B -- yes --> E[Local Markdown copy]
    B -- no --> A
```

Claude acts as the librarian: it suggests a category, explains why, and saves only after you say yes.

## How the data is organized

| # | Category | Code | What belongs |
|---|---|---|---|
| 01 | Index | IDX | The contents page |
| 02 | Planner | PLN | Daily notes and tomorrow's plan |
| 03 | PM Study | STU | Learning material |
| 04 | Research | RES | Market, user and competitor findings |
| 05 | Strategy & Ideas | STR | Vision, goals, MRD, prioritization |
| 06 | PRDs & Design | PRD | Requirements, user stories, flows |
| 07 | Tech, AI & Risk | TEC | Architecture, evals, testing, privacy |
| 08 | Roadmap & Launch | RMP | Roadmap, releases, go-to-market |
| 09 | Finance | FIN | Business case, budget, pricing |
| 10 | Metrics | MET | KPIs and experiments |
| 11 | Stakeholders | STK | Status updates and decisions |
| 12 | Dashboards | DSH | Dashboard links |

**Naming:** `CODE-NNN | Project | Title | vN`, for example `PRD-001 | MyProduct | Workout Planner | v1`. Local files use `-` instead of `|`, which Windows does not allow.

**Status:** Draft, In Review, Final. Only the owner marks a document Final.

**Filing rule:** file by purpose, not keywords. "How to write a PRD" is study material; an actual PRD is a PRD.

## Build it yourself

You need Claude with Claude Docs, a Trello connection, and the Claude desktop app for local files. Gmail is optional.

1. **Check access** to Trello, Claude Docs and email before changing anything.
2. **Create an empty Trello board** named "PM Hub", then ask Claude to add the 12 lists.
3. **Name three labels** by hand (board menu, then Labels): yellow Draft, orange In Review, green Final. The Trello connection used here could not rename labels.
4. **Ask Claude to create the index doc** with a category menu and one table per category.
5. **Create a local folder** and give Claude access to it.
6. **Create a Claude Project** named "PM Hub" and paste [`CLAUDE.template.md`](CLAUDE.template.md) into its instructions, after filling in your links. Claude Code users can save it as `CLAUDE.md`.
7. **Test** with one study note.

## Two copies, and their limits

- The local copy is written when you approve a save. It is **not a live sync**.
- If you edit a doc yourself, ask Claude to `sync`.
- Your computer must be on, with the desktop app open and the folder connected.
- Trello holds links and status, not the document itself.
- A local drive is a second copy, not a full backup plan. Back up the folder too.
- Never put passwords or private data in cards or docs.

## Why it helps

For product managers, and any manager who handles many documents:

- **Find things fast:** one index, predictable names.
- **See status at a glance:** no opening files to check.
- **Own your data:** readable Markdown files on your drive.
- **Hand over cleanly:** a teammate can follow the same structure.
- **Learn the job:** choosing a category makes you ask what a document is for.

These are the intended benefits; they have not been measured yet.

## Daily commands

| Command | What it does |
|---|---|
| `file <link>` | Categorize and save an existing doc |
| `sync` | List what changed or is missing |
| `dashboard <link>` | Record a dashboard and its access level |
| `end day` | Save tomorrow's top 3 |
| `start day` | Show the latest plan |
