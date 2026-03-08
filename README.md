# 🧠 Examguruz

**AI-powered SAT preparation platform with adaptive question generation, Study Mode, and Practice Mode.**

🔗 **Live:** [examguruz.com](https://examguruz.com)

---

## Overview

Examguruz helps students prepare for the SAT using AI-generated questions that adapt to their skill level. Instead of static question banks, the platform generates fresh, topic-specific questions on demand using OpenAI's API — with instant feedback and detailed explanations.

Two core modes:
- **Study Mode** — Learn topic-by-topic with explanations. Covers Reading, Writing & Language, and Math with progress tracking per topic.
- **Practice Mode** — Timed simulation of real SAT conditions with section scoring and performance summaries.

---

## Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | Angular |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| AI | OpenAI API (GPT) |
| Auth | JWT, bcrypt |
| DevOps | Docker, AWS, GitHub Actions, CI/CD |

---

## Key Features

- **AI question generation** — Structured prompt engineering produces SAT-standard questions by topic, difficulty, and format with plausible distractors
- **Study Mode** — Topic-by-topic learning with instant explanations and progress bars (Writing & Language, Grammar, Punctuation, Sentence Structure, etc.)
- **Practice Mode** — Timed sections simulating real SAT conditions with score summaries
- **Performance dashboard** — Tracks weak areas, completion rates, and score trends over time
- **Secure auth** — JWT-based authentication with bcrypt password hashing
- **Dockerized deployment** — Consistent environments across dev and production on AWS
- **CI/CD** — Automated testing and deployment via GitHub Actions

---

## Architecture

```
[Angular Frontend] → [Express.js API] → [OpenAI API]
                                       → [MongoDB]
                   ← [JWT Auth Layer]
                   
Deployed via Docker on AWS with GitHub Actions CI/CD
```

---

## Problem it solves

Traditional SAT prep uses static question banks that don't adapt to student weaknesses. Students waste time on mastered topics or skip weak areas. Existing platforms are expensive, rigid, and provide shallow feedback. Examguruz generates fresh, targeted questions on demand with meaningful, topic-specific explanations.

---


## Screenshots

> *Coming soon*

---

## License

MIT
