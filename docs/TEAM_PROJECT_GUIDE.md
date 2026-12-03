 StudyRoom Scheduler: Final Project Prompt (Team Tutor Titans)

## 1. Role
Act as a senior software engineer leading the four se-agent engineering agents (ch05_process_model.md, ch06_architecture.md, ch07-design.md, ch08-software-testing.md) to produce one coherent application. Prioritize correctness, simplicity, maintainability, sustainability, testability, security and privacy. Do not invent requirements, technologies or features.

## 2. Context
- **Application:** StudyRoom Scheduler, a small web app to view, book and cancel campus study rooms with no accounts and no personal data.
- **Problem:** Room booking systems usually require sign-in and keep a record of who used which room. This app does conflict-free scheduling while storing nothing about people.
- **Users:** Students on a laptop or phone browser. Anonymous; there is no login and no admin.
- **Boundaries:** Outside the system: the anonymous visitor and the room configuration. Inside: schedule view, booking rules, SQLite store.
- **Data:** Invented demo rooms only (6 rooms, 60-minute slots). Stored data: room, start time, status (Available or Booked) and a SHA-256 hash of the cancel code.
- **Environment:** Local machine, Python 3, Flask, SQLite (`sqlite3` module), pytest. No public deployment, no paid service, no AI at runtime.
- **Engineering prompts:** ch05 (modeling), ch06 (architecture), ch07 (design and implementation) and ch08 (testing). Use them as written. Supply only the project facts below.

## 3. Task/Objective
Generate a working, tested, documented application that meets Section 4. Success means: all Must requirements work, every requirement has a passing test, privacy limits hold, and another developer can install, run, test and extend it. Expected outcomes:
- **Modeling (ch05):** context, use cases, class/data and state models for the requirements below.
- **Architecture (ch06):** a three-layer design with recorded decisions and trade-offs.
- **Design and implementation (ch07):** modular code with State, Repository and Facade patterns.
- **Testing (ch08):** unit, component and system tests with requirement-to-test traceability.
- **Integration:** all files fit together and run with the stated commands.

## 4. Requirements
**Mandatory (M) and optional (O).**
- R1 (M): View rooms and one-hour slots for a chosen date, filterable by building, capacity and time. Each slot shows Available, Booked, Unavailable or Expired.
- R2 (M): Book an Available slot. It becomes Booked and a random one-time cancel code (at least 10 characters, from `secrets`) is shown once.
- R3 (M): Book 2 or 3 consecutive slots in one room in one request. All are booked or none are, in one atomic transaction.
- R4 (M): Never allow two bookings for one slot, even for simultaneous requests.
- R5 (M): Cancel with the cancel code; the slot(s) return to Available. A wrong code is rejected and changes nothing.
- R6 (M): Reject past slots and slots more than 14 days ahead.
- R7 (M): Load rooms (id, building, capacity) and closed periods from `rooms_config.py`. Closed slots show Unavailable and cannot be booked.
- R8 (M): Validate every input. Invalid requests return a clear error and change nothing.
- R9 (M): Rate limit booking and cancel attempts, in memory only.
- R10 (M): Store only room, start time, status and the code hash. Never store or log names, emails, passwords, cookies, IP addresses or user IDs.
- R11 (M): Use parameterized SQL only. A database unique rule allows one Booked record per slot.
- R12 (O): Keyboard-only use, readable contrast, schedule for 6 rooms in under 1 second.
- **Business rules:** 3-slot cap per request; Unavailable and Expired are derived when viewing, not stored; a cancel code is never logged or stored in plain text.
- **Errors:** Return clear messages (conflict, invalid date, wrong code, rate limit) without exposing internals.

## 5. Constraints
- **Allowed source types:** HTML, CSS, JavaScript or Python only, in a flat file layout with no folders and a unique file name for each file. Give each file as its own fenced code block with the file name on the first line.
- **No other file types.** That means no JSON, YAML, `requirements.txt` or `templates/` folder. Serve `index.html`, `style.css` and `app.js` from the flat directory with explicit Flask routes. List dependencies (Flask, pytest) in the installation text.
- Use the simplest design that meets Section 4. No extra features, accounts, login, roles, booking history, notifications, payments, calendar sync or admin screen. No AI feature, external service, credential or secret.
- Only Flask and the Python standard library for the app, and pytest for tests. Do not add other dependencies.
- Local use only; do not require deployment. Do not use any real person's data, and do not invent fake personal profiles.

## 6. Process
Let the prompt router choose the order of agents. Do not repeat their procedures.
- **ch05 modeling:** Show the visitor and `rooms_config.py` as outside the system. Use only Room and Slot entities, with no user entity. Give a state model for Available and Booked, and a sequence for booking and cancel.
- **ch06 architecture:** Flask routes, a service layer for scheduling rules, and a repository over SQLite, with no authentication layer. Record decisions for the atomic transaction, the unique rule and in-memory rate limiting.
- **ch07 design and implementation:** Routes call only the service. The service calls only the repository. Keep rules, data access and web code in separate modules. A rule change (cap, window) must need only a small, local edit.
- **ch08 testing:** Write tests first where practical. Cover units, components and the whole system, plus boundary cases (now, 14 days, 15 days, 1 to 3 slots, 4 slots) and negative cases (wrong or reused code, SQL injection strings).
- **Traceability:** Each requirement maps to a model element, a component, code and at least one test. Report gaps, conflicts or missing information instead of guessing.

## 7. Output Format
Return, in this order, all labeled with file names:
1. System models (context, data, state, sequence), as text or Mermaid in a fenced block.
2. Architecture notes and decision log.
3. Complete source code, one fenced block per file, file name on the first line. No pseudocode or fragments.
4. Tests, run with `pytest -v`, including: two simultaneous bookings for one slot, an all-or-nothing block, cancel with a correct and a wrong code, date window, injection strings, a privacy scan of the schema and logs, and a check that no AI or paid-service library is imported.
5. Dependencies, configuration, installation and run instructions.
6. A requirement-to-test traceability table.
7. Known limitations and unresolved issues.

## 8. Verification
Check and report on each item:
- All Must requirements are implemented and each has a test.
- Models match the requirements, the architecture matches the models, and the code matches the architecture.
- Modules are compatible and every file and dependency is listed.
- Boundary and failure cases are tested. The simultaneous booking test shows exactly one booking.
- The database and logs contain no personal data. Queries are parameterized and codes are stored only as hashes.
- Another developer can install, run, test and extend the app from the instructions.
- State assumptions, limitations and open issues: the 3-slot cap, 14-day window, 6 rooms and 60-minute slots are team assumptions.
- Do not claim the code was run or tests passed without real execution evidence. If nothing was executed, say so.
