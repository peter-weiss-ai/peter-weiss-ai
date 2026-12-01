**AI product development · LLM evaluation · agent reliability · applied data science**

I like building things that are actually useful, and I don't trust them until I've tested them. Every project here
has tests that run on each push and a section on what it can't do, and where the AI's judgment is the product (the
interview grader), a measurement of how often it gets it right. Claude Code writes most of the code; I decide what to
build, how it should work, and whether it's good enough. These are 10 of the 15+ projects I've built this way.

### LLM products and evaluation

| Project | What it is | What it shows | Demo |
|---|---|---|---|
| [mock-interviewer](https://github.com/peter-weiss-ai/mock-interviewer) | Timed data science and AI product interviews; Claude grades each attempt against a rubric. | An AI grader I tested against answers with known scores: same score 77% to 83% of the time | [Watch it grade](https://github.com/peter-weiss-ai/mock-interviewer/blob/main/docs/DEMO.md) |
| [job-scanner](https://github.com/peter-weiss-ai/job-scanner) | Claude Code skill: code filters job postings, Claude scores fit, the best arrive by email. | Using AI to judge job fit, without letting the posting text steer it | [See the sheet](https://github.com/peter-weiss-ai/job-scanner/blob/main/docs/DEMO.md) |
| [receipt-logger](https://github.com/peter-weiss-ai/receipt-logger) | Claude Code skill and CLI: reads a medical receipt, confirms the fields with you, files it in Drive and a Sheet. | An AI helper that asks before it files anything, and by default can reach only the files it created | [See a receipt filed](https://github.com/peter-weiss-ai/receipt-logger/blob/main/docs/DEMO.md) |

### Agent reliability and safety

| Project | What it is | What it shows | Demo |
|---|---|---|---|
| [scheduled-monitor-template](https://github.com/peter-weiss-ai/scheduled-monitor-template) | Scheduled "tell me when this changes" jobs, run by cron or an AI agent. | A scheduled job that reports its own failures; tests that catch all 31 bugs planted in the code | [See a dry run](https://github.com/peter-weiss-ai/scheduled-monitor-template#quick-start) |
| [apple-notes-format-guard](https://github.com/peter-weiss-ai/apple-notes-format-guard) | Checks what a script's or agent's Apple Notes edit destroyed, then verifies the repair. | Checking an edit against what was actually saved, not what the script says it did | [See a repair checked](https://github.com/peter-weiss-ai/apple-notes-format-guard#quick-start) |
| [agent-injection-scanner](https://github.com/peter-weiss-ai/agent-injection-scanner) | Finds prompt injection in what a coding agent reads, and risky actions after it. | How hidden instructions reach an AI agent; rules checked against 72 sample attacks and 75 harmless look-alikes written alongside them | [See a scan](https://github.com/peter-weiss-ai/agent-injection-scanner/blob/main/docs/DEMO.md) |

### Statistics, audio and decision rules

| Project | What it is | What it shows | Demo |
|---|---|---|---|
| [gravel-route-planner](https://github.com/peter-weiss-ai/gravel-route-planner) | Fits a ride-time model to past rides and checks a planned bike route. | A ride-time model with error bars, scored on rides left out of the fit | [See the map](https://github.com/peter-weiss-ai/gravel-route-planner/blob/main/docs/DEMO.md) |
| [rehearsal-splitter](https://github.com/peter-weiss-ai/rehearsal-splitter) | Proposes song cuts in a long recording; a person confirms before export. | Saying "Unknown" instead of guessing; found all 5 songs within half a second in a synthetic test | [See a recording split](https://github.com/peter-weiss-ai/rehearsal-splitter/blob/main/docs/DEMO.md) |
| [fantasy-lineup-monitor](https://github.com/peter-weiss-ai/fantasy-lineup-monitor) | Lineup advisor for Sleeper fantasy football that orders a move only when a fact forces one. | Rules for when to act on uncertain information; an optimizer that matches an exhaustive search on 1,000 rosters | [See a lineup report](https://github.com/peter-weiss-ai/fantasy-lineup-monitor/blob/main/docs/DEMO.md) |
| [drum-notation-player](https://github.com/peter-weiss-ai/drum-notation-player) | A web page that plays drum exercises written as text, drafts notation from a lesson recording, and prints practice sheets. | Playback that stays in time even when the browser lags, tested with a simulated late timer; a transcriber scored on 72 synthetic clips | [Try it live](https://peter-weiss-ai.github.io/drum-notation-player/) |

### Writing

A Financial AI series on LinkedIn about measuring LLM accuracy:

- [The importance of accurate numerical handling in LLM responses](https://www.linkedin.com/pulse/importance-accurate-numerical-handling-llm-responses-peter-weiss-nre5c/)
- [Case study: LLM response evaluation metrics](https://www.linkedin.com/pulse/case-study-llm-response-evaluation-metrics-peter-weiss-g62nc/)

<sub>All repos use synthetic or example data and were published as fresh histories, so commit counts are low.</sub>

### Contact

[LinkedIn](https://www.linkedin.com/in/peter-weiss-167817128/)
