## Peter Weiss

AI product manager and data scientist. I build AI agents and LLM features, and design the evaluations that decide
when they ship.

The repos below are personal projects built with Claude Code. Each ships with synthetic or example data only.
Every repo has a test suite that runs on GitHub Actions and a README that says what it does, how to run it, and
what it can't do. They are 10 of the 15+ projects I've built with Claude Code. Each repo started from a single clean
commit, so none of my personal data is in its history.

### AI agents and evaluation

| Repo | What it does |
|---|---|
| [job-scanner](https://github.com/peter-weiss-ai/job-scanner) | A Claude Code skill that watches company job boards for new postings that fit your settings, has Claude judge each one, and emails you the good ones. |
| [mock-interviewer](https://github.com/peter-weiss-ai/mock-interviewer) | A timed mock-interview screen for data science and AI product interviews: scripted sessions with follow-ups, a code box that runs SQL and Python against practice data, and grading by Claude against a written rubric. |
| [agent-injection-scanner](https://github.com/peter-weiss-ai/agent-injection-scanner) | A read-only scanner that checks the files a coding agent loads on its own, and its transcripts, for prompt-injection text, hidden characters and risky follow-on actions. |
| [apple-notes-format-guard](https://github.com/peter-weiss-ai/apple-notes-format-guard) | A guard for scripts and agents that edit Apple Notes: it detects the formatting a scripted write removed and plans and checks the repair. |

### Data and modelling

| Repo | What it does |
|---|---|
| [fantasy-lineup-monitor](https://github.com/peter-weiss-ai/fantasy-lineup-monitor) | A lineup advisor for Sleeper fantasy football leagues that says "do this" only when a fact forces a move, and explains everything else. |
| [gravel-route-planner](https://github.com/peter-weiss-ai/gravel-route-planner) | Checks a planned bike route before the ride: smoothed climbing, a pace model fitted to your own rides, surface screening from OpenStreetMap tags, and a check that the router didn't change the route. |

### Tools

| Repo | What it does |
|---|---|
| [rehearsal-splitter](https://github.com/peter-weiss-ai/rehearsal-splitter) | Helps cut a long rehearsal or live audio recording into songs: it proposes which song each stretch is and where the gaps are, a person confirms the cut times, then it exports each song, tags MP3 files and draws album covers. |
| [drum-notation-player](https://github.com/peter-weiss-ai/drum-notation-player) | A static web page that turns drum exercises written in a small text notation into sheet music and plays them in the browser. |
| [receipt-logger](https://github.com/peter-weiss-ai/receipt-logger) | Files medical receipts for a health savings or flexible spending account: uploads each one to a Google Drive folder you choose and logs it in a Google Sheet. |
| [scheduled-monitor-template](https://github.com/peter-weiss-ai/scheduled-monitor-template) | A tested template for a scheduled "watch something and tell me when it changes" job: fetch, parse, diff, alert once, survive failures. |

### Writing

A Financial AI series on LinkedIn about measuring LLM accuracy:

- [The importance of accurate numerical handling in LLM responses](https://www.linkedin.com/pulse/importance-accurate-numerical-handling-llm-responses-peter-weiss-nre5c/)
- [Case study: LLM response evaluation metrics](https://www.linkedin.com/pulse/case-study-llm-response-evaluation-metrics-peter-weiss-g62nc/)

### Contact

[LinkedIn](https://www.linkedin.com/in/peter-weiss-167817128/)
