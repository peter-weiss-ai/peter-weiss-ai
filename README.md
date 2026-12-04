**AI Product Development · LLM Evaluation · Agent Reliability · Applied Data Science**

Every tool here started with a real problem: a chore I was tired of doing by hand, or something I needed and couldn't find. I like taking the friction out of everyday work.

Claude Code writes most of the code. I decide what to build, how it should work, and when it's good enough. I don't trust anything I build until I've tested it, so each project runs its tests on every push and says what it can't do. These are 10 of the 15+ projects I've built this way.

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/peter-weiss-ai/mock-interviewer"><img src="images/mock-interviewer.gif" width="100%" alt="The mock interviewer's review screen: the answer, what went wrong, and the solution run against the practice data"></a><br>
<a href="https://github.com/peter-weiss-ai/mock-interviewer"><b>mock-interviewer</b></a>: Claude grades a timed practice interview against a written rubric</td>
<td width="50%" valign="top"><a href="https://github.com/peter-weiss-ai/drum-notation-player"><img src="images/drum-notation-player.gif" width="100%" alt="A drum recording transcribed into notation, played back, and turned into a printable practice sheet"></a><br>
<a href="https://github.com/peter-weiss-ai/drum-notation-player"><b>drum-notation-player</b></a>: a drum recording in, sheet music and a practice sheet out</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/peter-weiss-ai/fantasy-lineup-monitor"><img src="images/fantasy-lineup-monitor.png" width="100%" alt="A fantasy football lineup card: four swaps forced by a bye, an Out tag, an empty slot and a claim, with advice kept separate"></a><br>
<a href="https://github.com/peter-weiss-ai/fantasy-lineup-monitor"><b>fantasy-lineup-monitor</b></a>: monitors a fantasy football lineup and suggests changes</td>
<td width="50%" valign="top"><a href="https://github.com/peter-weiss-ai/gravel-route-planner"><img src="images/gravel-route-planner.png" width="100%" alt="Five gravel loops found around one start point, drawn on a map in different colors, with each ride's distance, gravel share and climbing"></a><br>
<a href="https://github.com/peter-weiss-ai/gravel-route-planner"><b>gravel-route-planner</b></a>: finds gravel, road and trail rides around a start point, then checks each one</td>
</tr>
</table>

### LLM products and evaluation

| Project | What it is and what it shows |
|---|---|
| **[mock-interviewer](https://github.com/peter-weiss-ai/mock-interviewer)** | Timed data science and AI product interviews; Claude grades each attempt against a rubric.<br>**Shows:** An AI grader I tested against answers with known scores: same score 77% to 83% of the time<br>**Demo:** [Watch it grade](https://github.com/peter-weiss-ai/mock-interviewer/blob/main/docs/DEMO.md) |
| **[job-scanner](https://github.com/peter-weiss-ai/job-scanner)** | Claude Code skill: code filters job postings, Claude scores fit, the best arrive by email.<br>**Shows:** Using AI to judge job fit, without letting the posting text steer it<br>**Demo:** [See the sheet](https://github.com/peter-weiss-ai/job-scanner/blob/main/docs/DEMO.md) |
| **[receipt-logger](https://github.com/peter-weiss-ai/receipt-logger)** | Claude Code skill and CLI that keeps HSA paperwork in order: reads a medical receipt, confirms the fields with you, saves it to Drive and logs it in a Sheet.<br>**Shows:** An AI helper that asks before it files anything, and by default can reach only the files it created<br>**Demo:** [See a receipt filed](https://github.com/peter-weiss-ai/receipt-logger/blob/main/docs/DEMO.md) |

### Agent reliability and safety

| Project | What it is and what it shows |
|---|---|
| **[scheduled-monitor-template](https://github.com/peter-weiss-ai/scheduled-monitor-template)** | Scheduled "tell me when this changes" jobs, run by cron or an AI agent.<br>**Shows:** A scheduled job that reports its own failures; tests that catch all 31 bugs planted in the code |
| **[apple-notes-format-guard](https://github.com/peter-weiss-ai/apple-notes-format-guard)** | Checks what a script's or agent's Apple Notes edit destroyed, then verifies the repair.<br>**Shows:** Checking an edit against what was actually saved, not what the script says it did |
| **[agent-injection-scanner](https://github.com/peter-weiss-ai/agent-injection-scanner)** | Finds prompt injection in what a coding agent reads, and risky actions after it.<br>**Shows:** How hidden instructions reach an AI agent; rules checked against 72 sample attacks and 75 harmless look-alikes written alongside them<br>**Demo:** [See a scan](https://github.com/peter-weiss-ai/agent-injection-scanner/blob/main/docs/DEMO.md) |

### Statistics, audio and decision rules

| Project | What it is and what it shows |
|---|---|
| **[gravel-route-planner](https://github.com/peter-weiss-ai/gravel-route-planner)** | Finds bike rides around a start point, then checks each one's climbing, surfaces and ride time.<br>**Shows:** A search that asks a router for rides in every direction and ranks them by rules you can read; a ride-time model scored on rides left out of the fit<br>**Demo:** [See a search](https://github.com/peter-weiss-ai/gravel-route-planner/blob/main/docs/DEMO.md) |
| **[rehearsal-splitter](https://github.com/peter-weiss-ai/rehearsal-splitter)** | Proposes song cuts in a long recording; a person confirms before export.<br>**Shows:** Saying "Unknown" instead of guessing; found all 5 songs within half a second in a synthetic test<br>**Demo:** [See a recording split](https://github.com/peter-weiss-ai/rehearsal-splitter/blob/main/docs/DEMO.md) |
| **[fantasy-lineup-monitor](https://github.com/peter-weiss-ai/fantasy-lineup-monitor)** | Lineup advisor for Sleeper fantasy football that orders a move only when a fact forces one.<br>**Shows:** Rules for when to act on uncertain information; an optimizer that matches an exhaustive search on 1,000 rosters<br>**Demo:** [See a lineup report](https://github.com/peter-weiss-ai/fantasy-lineup-monitor/blob/main/docs/DEMO.md) |
| **[drum-notation-player](https://github.com/peter-weiss-ai/drum-notation-player)** | A web page that plays drum exercises written as text, drafts notation from a lesson recording, and prints practice sheets.<br>**Shows:** Playback that stays in time even when the browser lags, tested with a simulated late timer; a transcriber scored on 72 synthetic clips<br>**Demo:** [Watch it transcribe](https://github.com/peter-weiss-ai/drum-notation-player/blob/main/docs/DEMO.md) |

### Writing

A Financial AI series on LinkedIn about measuring LLM accuracy:

- [The importance of accurate numerical handling in LLM responses](https://www.linkedin.com/pulse/importance-accurate-numerical-handling-llm-responses-peter-weiss-nre5c/)
- [Case study: LLM response evaluation and metrics](https://www.linkedin.com/pulse/case-study-llm-response-evaluation-metrics-peter-weiss-g62nc/)

<sub>These repos were published as fresh histories, so commit counts are low.</sub>

### Contact

[LinkedIn](https://www.linkedin.com/in/peter-weiss-167817128/)
