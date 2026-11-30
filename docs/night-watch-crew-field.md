<!--
Paste into Devpost's "Best Kiro Crew App" field, with the repo URL:
https://github.com/charvimaurya/haunted-audit-crew
Delete this comment. Fill or delete any [bracket].
-->

## Night Watch: the ghost hunter that never sleeps

**Repo:** https://github.com/charvimaurya/haunted-audit-crew (MIT)

A fix tested once is a promise. Night Watch turns it into a nightly check. Every night at **02:00** it re-walks Haunted Audit's Send Payment journey and asks one question: *has a ghost come back?*

### What it does

- Runs the journey on two pages through the Haunted Audit API: the **haunted** page must come back BLOCKED, the **fixed** page must come back PASSED.
- If the fixed page is blocked, it reports a **returning ghost** in plain English, with the reason: *"the pay button could not be reached with the keyboard."*
- If the API is down, rate-limited or a run crashes, it says **"could not check"**. It never turns an outage into a fake pass or a fake failure.
- Writes a dated report every night (`reports/YYYY-MM-DD.md` and `.json`) and exits with a clear code: 0 all as expected, 1 returning ghost, 2 could not check.

### Proven on a real returning ghost

On 24 Nov we put the bug back on the fixed page. Night Watch reported:

> *Outcome: returning_ghost (exit code 1). A returning ghost: the fixed variant was blocked, reason code TARGET_NOT_FOCUSABLE, which means the pay button could not be reached with the keyboard.*

We restored the fix and the next check came back `all_as_expected`. Screenshots are in `docs/screenshots/`.

### How it uses Kiro Crew

One `app.json` brings together everything Crew offers:

| Crew feature | In Night Watch |
|---|---|
| **Cron job** | `0 2 * * *`, every night at 02:00 |
| **Agent** | `report_agent`: calls the check exactly once and writes a summary of at most 5 sentences, only from what the checker returned |
| **Skill** | `night-watch-report`: the checker's verdict is final; never invent a selector or reason; never change code; never claim WCAG compliance |
| **MCP server** | `night-watch`, one tool: `run_night_watch` (FastMCP, stdio) |

The agent **only reports**. It cannot edit files, open pull requests or run fixes. Results are always labelled "scripted mode", because no AI drives the journey.

### How we built it with Kiro

- **Spec first:** 12 requirements with numbered acceptance criteria, then design, then tasks (`.kiro/specs/night-watch/`).
- **Steering:** the product rules in one file Kiro reads every time.
- **Hook:** saving any Night Watch Python file runs the test suite.
- **Property-based tests (Hypothesis):** for *every* combination of run status and verdict, a blocked fixed page is a returning ghost and a crashed run is "could not check". Every report survives a save-and-reload unchanged. **94 tests**, no network, no real waiting (a fake clock).

### Honest limitation

In Kiro Crew 0.13.1 on Windows, the app installs, is trusted and its nightly job runs. Crew's agent could not reach the app's MCP server (gateway log: `mcp_gateway=off`), so the agent says "could not check" instead of guessing. The same tool works from Kiro IDE chat. We raised it in the Kiro Discord.
<!-- If the python3 -> python fix in app.json solves it, replace this section with: "Tested end to end in Kiro Crew [version] on [OS]: the nightly job calls run_night_watch and the agent posts the summary." -->
