# Safety guard

`AGENTS.md` *asks* DAVE to check with you before deleting, sending or publishing. The guard *enforces* it. It checks every tool call before it runs, whatever the model decided, and it records what happened so you can look back.

The rules live in `.pi/guard.jsonc`, a short file you edit in VS Code. A change works as soon as you save. The full reference is in the [README's safety interlock section](https://github.com/thesawdawg/agent-dave#safety-interlock).

## How a call is decided

1. **Rules.** Each rule picks a mode: `allow` runs it, `ask` asks you first, `never` blocks it. A `never` rule always wins; otherwise the first matching rule decides.
2. **The dial.** Anything no rule matches is decided by the `"dial"` line: `ask-before-everything`, `ask-before-changes`, `ask-before-anything-leaves` (the default) or `just-do-it`.
3. **The judge (optional).** A decision model can check commands no rule expected. See [the judge](https://github.com/thesawdawg/agent-dave#super-advanced-a-model-as-the-judge).
4. **The last look.** Right before anything runs, however it was allowed, a short fixed list of catastrophic commands (`rm -rf ~`, formatting a disk …) stops again and runs only if you type `RUN`.

When the guard asks, you can answer **Yes, once**, **Yes, for the rest of this session**, **No**, or save your answer as a rule with **Always allow** or **Always block**.

## Classroom mode

A teacher can add a **classroom file** on top of your own rules: base rules for every lesson, plus lessons you switch between. Turn it on in `.pi/guard.jsonc` with `"classroom": "<path to the file>"`. The repo has a sample in [examples/classroom/](https://github.com/thesawdawg/agent-dave/tree/main/examples/classroom).

- **Both decide, the stricter wins.** Your rules and the teacher's each decide every call: allow < ask < never. You can make a lesson stricter, not looser. The `just-do-it` dial skips only your own questions, and **Always allow** isn't offered when the teacher's file is asking.
- **Lessons.** `/guard lesson` lists them and `/guard lesson <name>` switches, for this session. A lesson can narrow DAVE to a few tools, such as only reading in week 1; the others are hidden until you switch back with `/guard lesson none`.
- **Notes.** When a teacher's rule asks or blocks, you see the teacher's note, such as *Ask me before adding packages*.
- **A broken file** (missing, or with a mistake) makes the guard ask before every change until it's fixed.

It guides good-faith students; it isn't a lock. The audit trail records which classroom file and version were in force, and every lesson switch.

## The audit trail

Every session gets an audit file, so you can see exactly what DAVE did. It's on whether or not the guard is on.

| It records | It never records |
| --- | --- |
| The rules in force when the session starts | Tool output (file contents, command output) |
| Each tool call: what it was, the verdict, which rule decided, your answer, and whether it ran | API keys or passwords |
| Every change: `/guard off` or `on`, an edit to `guard.jsonc`, a saved rule, the judge connected or disconnected | |

- **Where:** `~/.pi/agent/sessions/<project>/guard-audit/`, one file per session, named like the session. pi's own session file isn't changed. Sessions that aren't saved use `~/.pi/agent/guard-audit/`.
- **How long:** 14 days, then the file is deleted when a session starts. Change it in `.pi/guard.jsonc`: `"audit": { "keepDays": 30 }`.
- **Stays here:** nothing is sent anywhere. Each session says where its file is when it starts.

To hand in a record (for example, when a teacher asks), run `/guard audit export`. It writes `guard-audit-<date>-<id>.md` into the DAVE folder: the rules, the changes, and every call the guard asked about or blocked. Open it before you share it, since commands can contain names or file paths.

## Commands

| In pi | What it does |
| --- | --- |
| `/guard` | Lists the rules as the guard understands them, and where the audit file is |
| `/guard test rm notes.md` | Shows which rule decides a command (and, with a classroom file, both layers' verdicts) |
| `/guard test-file .env` | Shows which rule decides writing a file |
| `/guard lesson` · `/guard lesson <name>` · `/guard lesson none` | Lists the classroom file's lessons, or switches (for this session) |
| `/guard off` · `/guard on` | Pauses or resumes the rules for this session (the last look and the audit keep running) |
| `/guard audit` | Shows this session's audit file and its totals |
| `/guard audit export` | Writes a readable copy of the audit to hand in |
| `/guard judge` · `/guard judge setup` · `/guard judge off` | Checks, connects or disconnects the judge |

Something not working? See [Troubleshooting](Troubleshooting).
