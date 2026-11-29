Data scientist and AI product manager. I build AI agents and LLM features, and design the evaluations that decide
when they ship. These are 10 of the 15+ personal projects I've built with Claude Code. Every repo has tests that run
on GitHub Actions and a Limits section that says what it can't do.

### Start here

- **[mock-interviewer](https://github.com/peter-weiss-ai/mock-interviewer)**, LLM as grader: timed data science and
  AI product interviews (48 sessions, including AI-eval and LLM-judge cases) that run your SQL and Python. Claude then
  grades each attempt against a written rubric; in a two-round study on 20 made-up attempts, its scores matched ones
  set in advance 77% to 83% of the time and were within 1 point in 148 of 150 gradings.
- **[agent-injection-scanner](https://github.com/peter-weiss-ai/agent-injection-scanner)**, agent security: finds
  hidden instructions aimed at a coding agent in the files it loads and the pages it reads. All 72 labelled attack
  samples match their rule and none of 75 look-alike benign texts raises an alert (a regression set, not a detection
  rate). No model in the loop, by design.
- **[job-scanner](https://github.com/peter-weiss-ai/job-scanner)**, LLM as judge: code filters and remembers, Claude
  scores fit from 1 to 5 against a written rubric, and the one outward action, an email, is guarded in code.

### AI agents and LLM evaluation

| Repo | What it is | What it shows |
|---|---|---|
| [mock-interviewer](https://github.com/peter-weiss-ai/mock-interviewer) | Timed data science and AI product interviews; Claude grades each attempt against a rubric. | Rubric and LLM-grader design; a measured grader-agreement study |
| [agent-injection-scanner](https://github.com/peter-weiss-ai/agent-injection-scanner) | Finds prompt injection in what a coding agent reads, and risky actions after it. | Agent threat model; a labelled set of 72 attacks and 75 near-misses |
| [job-scanner](https://github.com/peter-weiss-ai/job-scanner) | Claude Code skill: code filters job postings, Claude scores fit, the best arrive by email. | LLM as judge; untrusted input kept out of the model's instructions |
| [scheduled-monitor-template](https://github.com/peter-weiss-ai/scheduled-monitor-template) | Scheduled "tell me when this changes" jobs, run by cron or an AI agent. | A deterministic watchdog around a job that can fail; tests that catch 31 of 31 planted bugs |
| [apple-notes-format-guard](https://github.com/peter-weiss-ai/apple-notes-format-guard) | Checks what a script's or agent's Apple Notes edit destroyed, then verifies the repair. | Verifying an agent's write against stored data, not a read-back |
| [receipt-logger](https://github.com/peter-weiss-ai/receipt-logger) | Claude Code skill and CLI: reads a medical receipt, confirms the fields with you, files it in Drive and a Sheet. | A human confirmation step; least-privilege access |

### Statistics and decision rules

| Repo | What it is | What it shows |
|---|---|---|
| [gravel-route-planner](https://github.com/peter-weiss-ai/gravel-route-planner) | Fits a ride-time model to past rides and checks a planned bike route. | Least squares with standard errors and leave-one-out error |
| [rehearsal-splitter](https://github.com/peter-weiss-ai/rehearsal-splitter) | Proposes song cuts in a long recording; a person confirms before export. | Abstains rather than guesses; 5 of 5 songs found within 0.43 s on a known-answer test |
| [fantasy-lineup-monitor](https://github.com/peter-weiss-ai/fantasy-lineup-monitor) | Lineup advisor for Sleeper fantasy football that orders a move only when a fact forces one. | Decision rules under uncertainty; an optimizer that matches brute force on 1,000 random rosters |

Also built: [drum-notation-player](https://github.com/peter-weiss-ai/drum-notation-player), a web page that turns
text drum notation into sheet music and plays it.

### Writing

A Financial AI series on LinkedIn about measuring LLM accuracy:

- [The importance of accurate numerical handling in LLM responses](https://www.linkedin.com/pulse/importance-accurate-numerical-handling-llm-responses-peter-weiss-nre5c/)
- [Case study: LLM response evaluation metrics](https://www.linkedin.com/pulse/case-study-llm-response-evaluation-metrics-peter-weiss-g62nc/)

<sub>All repos use synthetic or example data and were published as fresh histories, so commit counts are low.</sub>

### Contact

[LinkedIn](https://www.linkedin.com/in/peter-weiss-167817128/)
