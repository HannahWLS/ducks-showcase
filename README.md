# <img src="icon.svg" alt="" width="44" align="top"> Ducks

**All our ducks in a row.** Ducks is a planner for one family's home life, the kids' jobs and freelance work, all in one place. I built it for my own family on the [Dev Academy](https://devacademy.co.nz) full-stack boilerplate, and it runs every day on our phones, a Mac and an iPad on the fridge.

This is a showcase: screenshots, diagrams and notes on how Ducks is built. The code itself is private. The screenshots use made-up demo data, not our real family's.

## What it does

- **Today**: a day timeline you can time-block by dragging to-dos onto it and stretching them. It also has reminders, what's coming up and quick lists.
- **Calendar**: month and week views, events over several days, repeating events, and filtering by person.
- **Home / Family**: to-dos and a shopping list, grouped into categories you can drag between.
- **Kids**: a dashboard for each child with routines (morning, evening) and chores. Ticking a job earns **ducks**, which the kids spend on rewards. A history screen lets a grown-up review and correct the ducks.
- **Work**: client projects with phases, items, estimates, costs and a running timer.
- **Ask Ducks**: type or say something like "Mia has a party Saturday 1 till 3, remind me to buy a present". Claude proposes the events and to-dos, and nothing is saved until you confirm.
- **Family view**: a per-device switch for the fridge. It greets the whole family and hides work to-dos.
- **Stays fresh**: data refetches every minute, and open windows offer a refresh after each deploy.

## Screenshots

**Today**: the day as a timeline, with reminders and what's coming up.

![Today screen](screenshots/today.png)

**Calendar**: month view, filtered by person, with the selected day beside it.

![Calendar](screenshots/calendar.png)

**Home / Family**: to-dos in categories you can drag between.

![Home to-dos](screenshots/todos.png)

**Kids**: each child's routines and chores. Ticking a job earns ducks towards a reward.

![A kid's dashboard](screenshots/kids.png)

**Duck history**: where every duck came from, with adjustments a grown-up can make.

![Duck history](screenshots/ducks-history.png)

**Work**: client projects with phases, estimates, costs and time tracking.

![Work projects](screenshots/work.png)

![A project plan](screenshots/project.png)

**On a phone**, and **family view** on the fridge tablet (no work to-dos, just the family's day):

<p>
  <img src="screenshots/phone-today.png" alt="Today on a phone" width="260">
  <img src="screenshots/phone-kids.png" alt="A kid's dashboard on a phone" width="260">
  <img src="screenshots/family-view.png" alt="Family view on a tablet" width="390">
</p>

## Tech

| Layer | What |
|---|---|
| Client | React 18, TypeScript, Vite, React Router 7, TanStack Query 5, Tailwind CSS |
| Server | Node, Express, Knex, Zod |
| Auth | Auth0 (client SDK + `express-jwt` / `jwks-rsa` on the server) |
| Database | Postgres on Supabase in production; SQLite for development and tests |
| AI | Claude via the Anthropic SDK (structured output) |
| Hosting | Render (free web service), deployed from `main` |
| Tests | Vitest + Supertest, plus `npm run test:pg` against a real Postgres |

---

# How it's built

The rest of this README answers the questions I asked while building Ducks. I've left them in as notes for anyone learning how a full-stack app fits together.

## 1. Where is the real data saved?

```mermaid
flowchart LR
  subgraph Production
    R[Render web service] -->|DATABASE_URL, SSL| S[(Supabase Postgres)]
  end
  subgraph "My Mac"
    L[(SQLite dev.sqlite3)]
    B[server/db/backups/*.json]
  end
  S -- "npm run db:backup:prod (read only)" --> B
  S -- "npm run db:pull (read only)" --> L
  L -- "npm run db:copy-to-prod (empty database only)" --> S
```

- **The live data is in Postgres on Supabase.** Render connects to it through `DATABASE_URL`, which is set in Render's environment and never committed.
- **Development and tests use SQLite.** `server/db/dev.sqlite3` is a throwaway local copy, and tests use an in-memory database.
- **Backups**: `npm run db:backup:prod` saves every row to JSON in `server/db/backups/`, which is gitignored. I run it before any migration goes out.
- **Refreshing local from live**: `npm run db:pull` opens production read-only (`default_transaction_read_only`), backs up the local database first, then copies the data across and checks it row by row.
- **Safety rules**: never run seeds or resets against production. `db:copy-to-prod` refuses a database that already has data in it.
- **Postgres and SQLite differ**, so inserts use `.returning('id')`, sums are wrapped in `Number()`, and `npm run test:pg` runs the server tests on a real throwaway Postgres.

## 2. How a request flows through the app

```mermaid
flowchart TD
  U([Tap or click]) --> C[React component]
  C --> H["TanStack Query hook<br/>(useTasks, useTick, …)"]
  H -->|cache hit| C
  H --> A["API client<br/>client/apis/*.ts"]
  A --> RQ["request.ts<br/>adds Authorization: Bearer token"]
  RQ -->|getAccessTokenSilently| AU[(Auth0)]
  RQ -->|HTTPS /api/v1/...| EX[Express server.ts]
  EX --> J{"checkJwt<br/>valid token?"}
  J -- no --> E401[401 Please sign in]
  J -- yes --> RT["Router<br/>server/routes/*.ts"]
  RT --> V{"Validate body<br/>server/validate.ts"}
  V -- invalid --> E400[400 with a message]
  V -- ok --> DB["DB functions<br/>server/db/*.ts (Knex)"]
  DB --> PG[(Postgres / SQLite)]
  PG --> DB --> RT -->|JSON| H
  H -->|"invalidate and refetch"| C
  RT -. "/assistant" .-> CL[[Claude API]]
```

Ask Ducks adds one step: the server sends Claude your words along with the family members, projects, upcoming events and today's date. It gets back a typed proposal (Zod schema) and checks it against real ids, then the client saves only the entries you ticked, through the normal endpoints.

## 3. The API contract

Every route is under `/api/v1` and needs `Authorization: Bearer <Auth0 access token>`. Bodies are JSON and use camelCase.

**Conventions**

- `POST` creates and returns `201 { id }`.
- `PATCH` changes only the fields sent and returns `204`, or `404` if the id doesn't exist.
- `DELETE` returns `204` or `404`.
- Errors are always `{ message }`: `400` invalid input, `401` not signed in, `404` not found, `500` "Something went wrong" (no stack traces).

| Resource | Endpoints |
|---|---|
| Members | `GET /members` · `POST /members` · `PATCH /members/:id` · `DELETE /members/:id` |
| Events | `GET /events` · `GET /events/:id` · `POST /events` · `PATCH /events/:id` · `DELETE /events/:id` |
| To-dos | `GET /tasks?list=home\|shopping\|work` · `POST /tasks` · `PATCH /tasks/:id` · `DELETE /tasks/:id` |
| To-do categories | `GET /task-categories?list=` · `POST` · `PUT /task-categories/order` · `PATCH /:id` (renaming moves its to-dos) · `DELETE /:id` |
| Projects | `GET /projects` (summaries) · `GET /projects/:id` (phases, items, time) · `POST` · `PATCH /:id` · `DELETE /:id` |
| Phases, items, time | `POST /phases` · `PATCH /phases/:id` · `DELETE /phases/:id`, and the same for `/items` and `/time` |
| Schedule | `GET /schedule/items?date=YYYY-MM-DD` (project items planned for a day) |
| Timer | `GET /timer` · `POST /timer` (start on an item) · `DELETE /timer` (stop and log the time) |
| Kids | `GET /kids?date=` (every child's board: lists, jobs with `done`, ducks, rewards) |
| Kids' lists | `POST /kids/lists` · `PUT /kids/lists/order` · `PATCH /kids/lists/:id` · `DELETE /kids/lists/:id` |
| Kids' jobs | `POST /kids/jobs` · `PATCH /kids/jobs/:id` (`listId` moves it) · `DELETE /kids/jobs/:id?date=` (also takes back today's ducks) |
| Ticks | `POST /kids/ticks` · `DELETE /kids/ticks` (`{ jobId, date }`) · `DELETE /kids/ticks/:id` (from history) |
| Rewards and claims | `POST /kids/rewards` · `PATCH /:id` · `DELETE /:id` · `POST /kids/claims` (fails if not enough ducks) · `DELETE /kids/claims/:id` |
| Duck history | `GET /kids/:memberId/history` · `POST /kids/adjustments` (`{ memberId, points, note }`) · `DELETE /kids/adjustments/:id` |
| Ask Ducks | `POST /assistant` (`{ text }` → `{ summary, actions[] }`, nothing saved) |

The shape of each body is a TypeScript interface shared by the client and server (in a `models/` folder), for example `TaskData` and `KidJobData`.

## 4. Database schema

```mermaid
erDiagram
  members ||--o{ event_members : "is in"
  events ||--o{ event_members : "has"
  members |o--o{ tasks : "assigned"
  events |o--o{ tasks : "reminder for"
  projects |o--o{ events : "work event"
  projects |o--o{ projects : "sub-project"
  projects ||--o{ phases : has
  phases ||--o{ items : has
  members |o--o{ items : "assigned"
  items ||--o{ time_entries : logs
  members ||--o{ kid_lists : has
  kid_lists ||--o{ kid_jobs : "holds (list_id)"
  members ||--o{ kid_jobs : owns
  kid_jobs ||--o{ kid_ticks : "ticked"
  members ||--o{ kid_ticks : earns
  members |o--o{ kid_rewards : "own or shared"
  kid_rewards |o--o{ kid_claims : "claimed as"
  members ||--o{ kid_claims : spends
  members ||--o{ kid_adjustments : "corrected by"

  members {
    int id PK
    string name
    string role
    string colour
    bool is_me
    bool is_child
  }
  events {
    int id PK
    string title
    string date
    string time
    string end_date
    string end_time
    string category
    string repeat
    string repeat_until
    int project_id FK
  }
  tasks {
    int id PK
    string title
    string list "home, shopping, work"
    string category
    string due_date
    int member_id FK
    int event_id FK
    bool done
    string repeat
    string plan_date
    string plan_time
    int plan_minutes
  }
  task_categories {
    int id PK
    string list
    string name
    int sort_order
  }
  projects {
    int id PK
    string name
    string client
    string status "active, on_hold, done"
    int rate
    string due_date
    int parent_id FK
  }
  phases {
    int id PK
    int project_id FK
    string name
    int sort_order
  }
  items {
    int id PK
    int phase_id FK
    string title
    string kind "task, expense"
    string status "todo, in_play, done"
    int estimate_minutes
    int cost
    int member_id FK
    string plan_date
    string plan_time
  }
  time_entries {
    int id PK
    int item_id FK
    string date
    int minutes
    string started_at "set while the timer runs"
  }
  kid_lists {
    int id PK
    int member_id FK
    string name
    string kind "routine, chore"
    int sort_order
    bool archived
  }
  kid_jobs {
    int id PK
    int member_id FK
    int list_id "plain column, see note"
    string title
    int points
    string repeat "daily, weekly, once"
    bool archived
  }
  kid_ticks {
    int id PK
    int job_id FK
    int member_id FK
    string period "day, week's Monday, or once"
    int points
  }
  kid_rewards {
    int id PK
    int member_id FK "null = shared"
    string title
    int cost
  }
  kid_claims {
    int id PK
    int member_id FK
    int reward_id FK
    string title
    int cost
    string date
  }
  kid_adjustments {
    int id PK
    int member_id FK
    int points "signed"
    string note
    string date
  }
```

Notes:

- **Ducks** = sum of ticks + sum of adjustments − sum of claims. The total is worked out each time it's needed, never stored.
- `kid_ticks` is unique on `(job_id, period)`, so a job can only be ticked once per day (or week).
- Claims copy the reward's title and cost, so the history stays right if the reward is edited later.
- `kid_jobs.list_id` is a plain integer, not a foreign key. Adding a foreign-key column makes SQLite rebuild the table, and the cascade would delete ticks. The app keeps it consistent instead.
- Dates are `YYYY-MM-DD` strings and times are `HH:MM`, so there are no timezone surprises.

## 5. State machines

### A to-do

```mermaid
stateDiagram-v2
  [*] --> Open: added
  Open --> Planned: dragged onto a day or time
  Planned --> Open: unplanned
  Planned --> Planned: moved or stretched
  Open --> Done: ticked
  Planned --> Done: ticked
  Done --> Open: unticked
  Done --> [*]
  note right of Done
    Ticking a repeating to-do
    also creates the next one,
    due on its next date
  end note
```

### A project item

```mermaid
stateDiagram-v2
  [*] --> todo
  todo --> in_play: started or timer running
  in_play --> done: ticked
  todo --> done: ticked
  done --> in_play: unticked
```

### A kid's job in one period (day or week)

```mermaid
stateDiagram-v2
  [*] --> NotDone: new day or week
  NotDone --> Done: tick (adds a kid_ticks row, ducks go up)
  Done --> NotDone: untick (row removed, ducks go down)
  Done --> Archived: removed with today's tick taken back
  NotDone --> Archived: removed
  Done --> [*]: period ends (the tick stays in history)
```

### Spending ducks

```mermaid
stateDiagram-v2
  [*] --> Saving
  Saving --> CanAfford: ducks reach the reward's cost
  CanAfford --> Confirming: tap the reward
  Confirming --> Saving: claimed (ducks go down)
  Confirming --> CanAfford: cancel
  Saving --> Saving: grown-up adjusts in history
```

### Signing in

```mermaid
stateDiagram-v2
  [*] --> Loading
  Loading --> SignedOut: no session
  Loading --> SignedIn: refresh token valid
  SignedOut --> Auth0: Sign in
  Auth0 --> SignedIn: redirected back
  SignedIn --> Auth0: token can't be renewed
  SignedIn --> SignedOut: Sign out
```

### Ask Ducks

```mermaid
stateDiagram-v2
  [*] --> Writing
  Writing --> Listening: tap the mic
  Listening --> Writing: stop (words added to the box)
  Writing --> Thinking: Ask
  Thinking --> Reviewing: Claude's proposal
  Thinking --> Writing: error shown
  Reviewing --> Writing: back to edit
  Reviewing --> Saving: Add ticked entries
  Saving --> [*]: saved, lists refresh
  Saving --> Reviewing: error (some may be saved)
```

## 6. Front-end state and how it changes

The client keeps three kinds of state, each in its own place.

**1. Server data, in the TanStack Query cache.** It's the only copy of family data in the browser.

| Query key | Holds | Refreshed by |
|---|---|---|
| `['members']` | the family | member edits |
| `['events']` | events (repeats expanded on the client) | event edits, Ask Ducks |
| `['tasks']` | every to-do | to-do edits, planning, Ask Ducks |
| `['categories', list]` | to-do categories | category edits |
| `['projects']`, `['projects', id]`, `['projects', 'schedule', date]` | work | item, phase or time edits |
| `['timer']` | the running timer | start or stop |
| `['kids', date]`, `['kids', 'history', id]` | kids' boards and duck history | ticks, claims, list or job edits |

```mermaid
sequenceDiagram
  participant UI as Component
  participant Q as Query cache
  participant API as Server
  UI->>Q: tick a job (useTick)
  Q->>Q: cancel refetches and save a snapshot
  Q-->>UI: show it ticked straight away (optimistic)
  Q->>API: POST /kids/ticks
  alt success
    API-->>Q: 201
  else failure
    API-->>Q: error
    Q-->>UI: roll back to the snapshot
  end
  Q->>API: invalidate ['kids'] and refetch
  API-->>Q: fresh boards
  Q-->>UI: re-render
```

- **Every query refetches every 60 seconds**, so a change made on one phone shows on the fridge within a minute.
- **Mutations** either update the cache optimistically (ticks, to-do checkboxes, drag and drop) or just invalidate the matching keys when they finish.

**2. Device settings, in `localStorage`.** These change how this device looks, not the data.

| Key | Effect |
|---|---|
| `ducks.familyView` | Family view on this device (`useSyncExternalStore`, so every component updates together, including in other tabs) |
| `ducks.calendarView` | Month or week |
| Auth0 refresh token | Stay signed in on the fridge and phones |

**3. Screen state, in React `useState`.** This is what's open right now, and it's lost on reload:

- the add or edit modal and the event detail (held in `Layout` and shared through `usePlanner()` context)
- the selected day and week on Today and the calendar
- the Ask Ducks steps (text, proposal, ticked entries)
- edit mode on a kid's board
- toasts, and the "Ducks has been updated · Refresh" banner, which shows when the server's build hash changes

The URL (React Router) holds which page you're on, and that's state too. For example, `/kids/3/ducks` is one child's duck history.

---

Made by Hannah Greenfield, with help from Claude.
