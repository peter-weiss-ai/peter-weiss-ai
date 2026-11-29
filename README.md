<!-- About: swap this paragraph for the LinkedIn About text once it's written. -->
I like turning a fuzzy problem into a small tool I can trust: a clear job, design decisions I can explain, tests that
run on every push, and an honest list of what it can't do. These are 10 of the 15+ projects I've built that way, with
Claude Code as my engineering partner: I own the product, the design and the evaluation, and Claude writes most of the
code.

### LLM products and evaluation

| Project | What it is | What it shows | Demo |
|---|---|---|---|
| [mock-interviewer](https://github.com/peter-weiss-ai/mock-interviewer) | Timed data science and AI product interviews; Claude grades each attempt against a rubric. | Rubric and LLM-grader design; a two-round grader-agreement study (77% to 83% exact agreement) | [Walkthrough](https://github.com/peter-weiss-ai/mock-interviewer/blob/main/docs/DEMO.md) |
| [job-scanner](https://github.com/peter-weiss-ai/job-scanner) | Claude Code skill: code filters job postings, Claude scores fit, the best arrive by email. | LLM as judge; untrusted input kept out of the model's instructions | [Walkthrough](https://github.com/peter-weiss-ai/job-scanner/blob/main/docs/DEMO.md) |
| [receipt-logger](https://github.com/peter-weiss-ai/receipt-logger) | Claude Code skill and CLI: reads a medical receipt, confirms the fields with you, files it in Drive and a Sheet. | A human confirmation step; least-privilege access | [Walkthrough](https://github.com/peter-weiss-ai/receipt-logger/blob/main/docs/DEMO.md) |

### Agent safety and reliability

| Project | What it is | What it shows | Demo |
|---|---|---|---|
| [agent-injection-scanner](https://github.com/peter-weiss-ai/agent-injection-scanner) | Finds prompt injection in what a coding agent reads, and risky actions after it. | Agent threat model; a labelled set of 72 attacks and 75 near-misses | [Walkthrough](https://github.com/peter-weiss-ai/agent-injection-scanner/blob/main/docs/DEMO.md) |
| [scheduled-monitor-template](https://github.com/peter-weiss-ai/scheduled-monitor-template) | Scheduled "tell me when this changes" jobs, run by cron or an AI agent. | A deterministic watchdog around a job that can fail; tests that catch 31 of 31 planted bugs | — |
| [apple-notes-format-guard](https://github.com/peter-weiss-ai/apple-notes-format-guard) | Checks what a script's or agent's Apple Notes edit destroyed, then verifies the repair. | Verifying an agent's write against stored data, not a read-back | — |

### Statistics, audio and decision rules

| Project | What it is | What it shows | Demo |
|---|---|---|---|
| [gravel-route-planner](https://github.com/peter-weiss-ai/gravel-route-planner) | Fits a ride-time model to past rides and checks a planned bike route. | Least squares with standard errors and leave-one-out error | [Walkthrough](https://github.com/peter-weiss-ai/gravel-route-planner/blob/main/docs/DEMO.md) |
| [rehearsal-splitter](https://github.com/peter-weiss-ai/rehearsal-splitter) | Proposes song cuts in a long recording; a person confirms before export. | Abstains rather than guesses; 5 of 5 songs found within 0.43 s on a known-answer test | [Walkthrough](https://github.com/peter-weiss-ai/rehearsal-splitter/blob/main/docs/DEMO.md) |
| [fantasy-lineup-monitor](https://github.com/peter-weiss-ai/fantasy-lineup-monitor) | Lineup advisor for Sleeper fantasy football that orders a move only when a fact forces one. | Decision rules under uncertainty; an optimizer that matches brute force on 1,000 random rosters | [Walkthrough](https://github.com/peter-weiss-ai/fantasy-lineup-monitor/blob/main/docs/DEMO.md) |
| [drum-notation-player](https://github.com/peter-weiss-ai/drum-notation-player) | A web page that turns text drum notation into sheet music and plays it. | A notation parser, SVG engraving and audio timed in the browser | [Live](https://peter-weiss-ai.github.io/drum-notation-player/) |

### Writing

A Financial AI series on LinkedIn about measuring LLM accuracy:

- [The importance of accurate numerical handling in LLM responses](https://www.linkedin.com/pulse/importance-accurate-numerical-handling-llm-responses-peter-weiss-nre5c/)
- [Case study: LLM response evaluation metrics](https://www.linkedin.com/pulse/case-study-llm-response-evaluation-metrics-peter-weiss-g62nc/)

<sub>All repos use synthetic or example data and were published as fresh histories, so commit counts are low.</sub>

### Contact

[LinkedIn](https://www.linkedin.com/in/peter-weiss-167817128/)
