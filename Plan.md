# Final Plan: Junior Python Backend Developer (Day-Wise)

**Target role:** Junior Python Backend Developer
**Start:** Monday, 28 Dec 2026
**Fast-track target:** 16 weeks (ends Sunday, 18 Apr 2027)
**Safe deadline:** 26 weeks (ends Sunday, 27 Jun 2027)
**Time:** Mon-Fri 1 hr, Sat-Sun 3+ hrs

---

## How to Follow This Plan

1. Do the task for the day. Type the code yourself.
2. **Stuck for 5 minutes? Ask for a hint.** Don't waste the hour.
3. Commit your code to GitHub at the end of every session (after Week 1).
4. Every Sunday, check the **gate** for that phase. If you pass, move on.
5. If you are behind, don't skip ahead. Do the missed day's task next, and the plan slides forward. You have 10 spare weeks before the safe deadline.
6. **AI rule:** in Weeks 1-6, AI is a tutor only (explain, hint, review). Write the code yourself. From Week 7, AI can help with boring parts, but you must understand every line.
7. **Weekday routine (1 hr):** 10 min review, 15 min learn, 30 min practice, 5 min commit.

---

# PHASE 1: Python + Git (Weeks 1-3)

## Week 1: Python Basics

| Day | Task |
|---|---|
| Mon | Install Python, VS Code. Variables, `print`, f-strings. Write 5 small programs |
| Tue | Conditions (`if/elif/else`). Write a grade calculator |
| Wed | Loops (`for`, `while`, `range`). Print even numbers, sum 1 to 100 |
| Thu | Functions, parameters, `return`. Write `add`, `is_even`, `is_passing` |
| Fri | Mixed practice: for `scores = [90, 45, 78, 60, 30]`, print PASS/FAIL per score and count passes |
| Sat | Mini project 1: number guessing game or simple calculator (3 hrs) |
| Sun | Install Git, create GitHub account, push your Week 1 files. Review the week |

## Week 2: Data Structures

| Day | Task |
|---|---|
| Mon | Lists: indexing, `append`, `remove`, slicing |
| Tue | List methods, loops over lists, list comprehensions |
| Wed | Dictionaries: keys, values, loops, nested dicts |
| Thu | Strings: split, join, replace, upper/lower, formatting |
| Fri | Tuples and sets. Practice: remove duplicates, count word frequency |
| Sat | Mini project 2: contact book (add, search, delete contacts) (3 hrs) |
| Sun | Finish contact book, push to GitHub, review the week |

## Week 3: Files, Errors and Modules

| Day | Task |
|---|---|
| Mon | Read and write text files |
| Tue | JSON: read and write `.json` files |
| Wed | Error handling: `try/except`, raising errors |
| Thu | Modules, imports, `pip`, virtual environments (`venv`) |
| Fri | Practice: split a script into 2 files and import between them |
| Sat | Mini project 3: command-line to-do app saving to JSON (3 hrs) |
| Sun | Add a README, push, **Gate 1 check** |

**Gate 1:**
- [ ] I can write functions, loops and dictionary programs without copying
- [ ] I can read and write JSON files
- [ ] I have 3+ projects on GitHub
- [ ] I can explain every line of my own code

---

# PHASE 2: Backend Foundations (Weeks 4-6)

## Week 4: OOP and APIs

| Day | Task |
|---|---|
| Mon | Classes and objects: `class`, `__init__`, attributes |
| Tue | Methods, one class using another. Rewrite part of the to-do app with a class |
| Wed | Type hints (`def add(a: int, b: int) -> int`) |
| Thu | HTTP and REST: GET, POST, PUT, DELETE, status codes (200, 201, 400, 404, 500) |
| Fri | `requests` library: call a public API and read the JSON |
| Sat | Mini project 4: script that fetches data from a public API and saves it (3 hrs) |
| Sun | Rewrite the to-do app with classes and type hints, push |

## Week 5: SQL

| Day | Task |
|---|---|
| Mon | Install SQLite viewer. `CREATE TABLE`, `SELECT`, `WHERE` |
| Tue | `INSERT`, `UPDATE`, `DELETE` |
| Wed | `JOIN` (two tables) |
| Thu | `ORDER BY`, `GROUP BY`, `COUNT`, `LIMIT` |
| Fri | Practice: write 10 queries from scratch |
| Sat | Python + SQLite (`sqlite3` module): contact app that stores data in a database (3 hrs) |
| Sun | Move the to-do app from JSON to SQLite, push |

## Week 6: Project Habits

| Day | Task |
|---|---|
| Mon | Project folder structure, `requirements.txt` |
| Tue | Environment variables and `.env` files (never commit secrets) |
| Wed | Git branches, `.gitignore`, clear commit messages |
| Thu | Basic `pytest`: write 3 simple tests for your own functions |
| Fri | SQL practice: 15 more queries (joins, grouping) |
| Sat | Pick your main project idea (for example, a task tracker). Write down its features and database tables (3 hrs) |
| Sun | **Gate 2 check** |

**Gate 2:**
- [ ] I can write 15 SQL queries without help
- [ ] I can explain GET, POST, PUT, DELETE and common status codes
- [ ] I can write a class and call an API with `requests`
- [ ] I have a main project idea written down

---

# PHASE 3: Main Project, FastAPI + PostgreSQL (Weeks 7-9)

## Week 7: FastAPI Basics

| Day | Task |
|---|---|
| Mon | Install FastAPI and Uvicorn. Build a "hello" route and open `/docs` |
| Tue | Path parameters and query parameters |
| Wed | Request body with Pydantic models |
| Thu | Response models and status codes |
| Fri | Error handling with `HTTPException` |
| Sat | Build a full CRUD API using an in-memory list (3 hrs) |
| Sun | Clean up, README, push |

## Week 8: PostgreSQL

| Day | Task |
|---|---|
| Mon | Install PostgreSQL, create a database, connect with a client |
| Tue | SQLAlchemy: define your first table as a model |
| Wed | Connect FastAPI to PostgreSQL |
| Thu | Create and read tasks from the database |
| Fri | Update and delete |
| Sat | Complete CRUD with PostgreSQL (3 hrs) |
| Sun | Write the README (how to run it), push |

## Week 9: Cleaner Project

| Day | Task |
|---|---|
| Mon | Dependency injection (`Depends`) for the database session |
| Tue | Validation rules and better error messages |
| Wed | Filtering and pagination on the list route |
| Thu | Split into routers and folders |
| Fri | Clean up code, add type hints everywhere |
| Sat | Finish any missing feature (3 hrs) |
| Sun | **Gate 3 check.** Add the project to your resume |

**Gate 3:**
- [ ] Full CRUD with validation and error messages
- [ ] It runs on PostgreSQL
- [ ] I can explain the project structure and each route
- [ ] README explains how to run it
- [ ] Code is on GitHub

---

# PHASE 4: Make It Realistic (Weeks 10-12)

## Week 10: Login

| Day | Task |
|---|---|
| Mon | Password hashing (never store plain passwords) |
| Tue | Users table and register route |
| Wed | Login route and JWT tokens |
| Thu | Protect routes (only logged-in users) |
| Fri | Practice and fix bugs |
| Sat | Finish authentication end to end (3 hrs) |
| Sun | Review and explain how JWT login works in your own words (write it down) |

## Week 11: Relations, Logging, Security

| Day | Task |
|---|---|
| Mon | Table relations: users own tasks |
| Tue | Database migrations with Alembic (basic use) |
| Wed | Logging: write useful log messages |
| Thu | Config and secrets in environment variables |
| Fri | Security basics: SQL injection, input validation, CORS |
| Sat | Make the app multi-user: each user sees only their tasks (3 hrs) |
| Sun | Push, review |

## Week 12: Quality

| Day | Task |
|---|---|
| Mon | Test the API with FastAPI's `TestClient`: first test |
| Tue | Tests for login and register |
| Wed | Tests for task CRUD |
| Thu | Fix the bugs your tests find |
| Fri | Code cleanup: names, type hints, comments where needed |
| Sat | Final polish (3 hrs) |
| Sun | **Gate 4 check** |

**Gate 4:**
- [ ] Login works and routes are protected
- [ ] Passwords are hashed and no secrets are in the code
- [ ] Logging is added
- [ ] Core routes have tests
- [ ] I can explain how login and JWT work

---

# PHASE 5: Deploy and Polish (Weeks 13-14)

## Week 13: Docker and Deployment

| Day | Task |
|---|---|
| Mon | Docker concepts: image, container |
| Tue | Write a `Dockerfile` for your app |
| Wed | Docker Compose with PostgreSQL |
| Thu | Run the whole app with one command |
| Fri | Fix any Docker problems |
| Sat | Choose a host (Render, Railway or similar), start deploying (3 hrs) |
| Sun | Finish deployment and test the live link |

## Week 14: Finish and Present

| Day | Task |
|---|---|
| Mon | Fix remaining deployment problems |
| Tue | GitHub Actions: run tests on every push |
| Wed | Short async introduction (what `async def` does and when to use it) |
| Thu | Final README with screenshots and setup steps |
| Fri | Write a 2-minute explanation of the project (design, database, login) and practice it out loud |
| Sat | Update resume, LinkedIn and GitHub profile (3 hrs) |
| Sun | **Gate 5 check.** Start applying |

**Gate 5:**
- [ ] The app runs in Docker
- [ ] It is live online
- [ ] Tests run on GitHub automatically
- [ ] Resume and LinkedIn are updated

---

# PHASE 6: Apply and Interview (Weeks 15-16 and beyond)

## Weeks 15-16

| Day | Task |
|---|---|
| Mon | 30 min: Python interview questions. 30 min: apply to 2-3 jobs |
| Tue | 30 min: SQL interview questions. 30 min: apply to 2-3 jobs |
| Wed | 30 min: FastAPI/REST/login questions. 30 min: apply |
| Thu | 30 min: easy coding problems (lists, dictionaries, strings). 30 min: apply |
| Fri | 30 min: explain your project out loud. 30 min: follow up on applications |
| Sat | Mock interview (with a friend or AI), then improve the project or add one feature (3 hrs) |
| Sun | Apply in a batch, review feedback, plan the next week |

**Weekly target:** 10+ applications.

## After Week 16 (until the 26-week deadline)

- Keep applying 10+ jobs a week.
- 1 easy coding problem a day.
- Add one feature to your project each weekend.
- Ask your manager about an internal move to a developer team.
- Apply to startups and small companies as well, since they hire juniors more often.
- If no offers arrive by Week 26, consider data engineer or data analyst roles. The Python and SQL skills transfer directly.

---

## Progress Tracker

- [ ] Week 3: Gate 1 passed
- [ ] Week 6: Gate 2 passed
- [ ] Week 9: Gate 3 passed
- [ ] Week 12: Gate 4 passed
- [ ] Week 14: Gate 5 passed, live link ready
- [ ] Week 16: 10+ applications per week

## Honest Expectations

- Ready to interview by Week 14-16: realistic if you follow the weekends.
- A job offer within 6 months: possible, but not guaranteed. Only a small share of tech postings in India target entry-level candidates, so applying widely and having a strong, explainable project matters most.