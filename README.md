# Krishkumar Modiya

B.Tech (ICT) student at Dhirubhai Ambani University (formerly DA-IICT), interested in software engineering, backend development, systems programming, and building tools that solve practical problems.

I enjoy understanding how software works under the hood and building across the stack—from concurrent network services and static code-analysis tools to backend systems and full-stack applications.

---

## Featured Projects

### 1. [Tracegraph](https://github.com/Krish6123/tracegraph) · [v0.1.0 Release](https://github.com/Krish6123/tracegraph/releases/tag/v0.1.0)
`Python` · `FastAPI` · `SQLAlchemy` · `React` · `TypeScript` · `Cytoscape.js` · `Docker`

Codebase intelligence and change-impact analysis platform for Python repositories.
- Parses `.py` source trees using Python's `ast` module—without executing target code—to extract files, classes, functions, imports, calls, and instantiations into a directed dependency graph.
- Separates structural containment (`CONTAINS`) from dependency propagation (`IMPORTS`, `CALLS`, `INSTANTIATES`) for direct and transitive impact analysis, plus file-level Git baseline diff mapping.
- Interactive React/TypeScript workspace using Cytoscape.js (`ELK Layered` and `fCoSE` layouts), backed by FastAPI, SQLite/PostgreSQL persistence, Docker Compose, and CI covering 111 backend, 17 frontend, and 6 Playwright E2E tests.

### 2. [Fault-Tolerant Topic-Based File Distribution Service](https://github.com/Krish6123/fault-tolerant-file-distribution)
`C` · `POSIX Sockets` · `pthreads` · `Semaphores` · `Linux`

Concurrent TCP file distribution service designed for reliability under mid-transfer failures.
- Supports both single-threaded and semaphore-bounded multi-threaded server execution with parallel topic transfers.
- Implements chunk-level fault simulation and byte-offset `RESUME` checkpoint recovery persisted via `.session` files.
- Verified with automated loopback and bandwidth-throttled (`throttle_proxy.py`) benchmark runs.

### 3. [WorkSphere — Workload & Workflow Management System](https://github.com/khanjanshah2006/Workflow-Management-For-MNC) *(Team Project)*
`React` · `JavaScript` · `React Router` · `TanStack Query` · `Python` · `Alembic`

Collaborative multi-module workforce management application for project staffing, leave workflows, skill tracking, and internal support operations.
- **Backend contributions:** Implemented RBAC and IT support ticket escalation APIs (`Alembic` migrations and backend tests), HR leave policy and quota configuration endpoints, and notification API integrations.
- **Frontend contributions:** Built the IT support dashboard and ticket escalation UI, leave triage and conflict coverage views, skill request review queues, department teams console, project staffing views, and frontend integration tests.

### 4. [Concurrent Restaurant Order Management System](https://github.com/Krish6123/restaurant-order-management-system)
`C` · `POSIX Threads` · `Mutexes & Condition Variables` · `Named Pipes (FIFO)` · `Signals`

Linux concurrent systems simulation coordinating customer order producers and worker cook threads.
- Synchronizes shared order queues using mutexes and condition variables while bounding table capacity with semaphores.
- Streams order payloads across Named Pipes (FIFO) and notifies completion via POSIX signals (`SIGUSR1`).

### 5. [Debt Settlement Optimizer](https://github.com/Krish6123/Debt-Settlement-Optimizer) · [Live Demo](https://debt-settlement-htgx.onrender.com) *(Render free tier — may cold-start)*
`JavaScript` · `Node.js` · `Express.js` · `Greedy Algorithms`

Group expense settlement tool built with an Express backend and client UI.
- Computes net balances across multi-party transactions and applies a greedy minimum-cash-flow heuristic to reduce settlement transfers.

---

## Other Projects

- **[StreamHub — Video Streaming Platform Database](https://github.com/Krish6123/streamhub-video-streaming-database)** (`SQL`, `ER Modeling`) — Normalized relational schema, ER diagram, and SQL query suite modeling user accounts, subscriptions, episodes, watch history, and ratings.
- **[Map_leetcode](https://github.com/Krish6123/Map_leetcode)** (`C++`) — Data structures and algorithms solutions organized in C++.

---

## Technical Skills

- **Languages:** C, C++, Python, JavaScript, TypeScript, SQL, HTML/CSS
- **Systems & Networking:** POSIX Sockets (TCP), `pthreads`, Semaphores, Mutexes & Condition Variables, Named Pipes (FIFO), POSIX Signals, Linux
- **Backend & Databases:** FastAPI, Node.js, Express.js, SQLAlchemy, Alembic, REST APIs, SQLite, PostgreSQL
- **Frontend:** React, React Router, TanStack Query, Cytoscape.js, Vite
- **Testing & Tooling:** Pytest, Playwright, Git, GitHub Actions, Docker, Docker Compose, GNU Make

---

## Experience & Leadership

- **Team Leader — Academic Software Project** *(Dhirubhai Ambani University, 2 Semesters)*: Coordinated milestone planning, task breakdown, and integration across a two-semester team build.
- **Social Work Intern — Jeevantirth NGO** *(Dec 2025, Ahmedabad)*: Taught foundational subjects to underprivileged students during a one-month community service internship.

---

## Connect

- **GitHub:** [github.com/Krish6123](https://github.com/Krish6123)
- **LinkedIn:** [linkedin.com/in/krish-modiya](https://www.linkedin.com/in/krish-modiya)
- **Email:** [202401120@dau.ac.in](mailto:202401120@dau.ac.in)
