# Rules for every agent

## Before you start
1. Read `HANDOFF.md`, then `PLAN.md`.
2. Run `git status`, `git diff` and `git log -5 --oneline` (skip if Git isn't set up yet).
3. Run `python tests/test_all.py` if it exists.
4. If the notes and the code disagree, trust the code and tests, and record it in `HANDOFF.md`.

## While working
- Do only what the user asks. If they say "continue", do the next unfinished task, one at a time.
- Keep code simple and beginner friendly: small functions, clear names, standard library only.
- No front end. No new files or dependencies beyond `PLAN.md` without asking.
- All tests go in `tests/test_all.py`. It must write results to `test_log.txt`.
- Don't rewrite or refactor finished code unless asked.
- Never put passwords or API keys in any file.

## Saving progress
You may run out of tokens at any moment.
- When you start a task, and after each file you change, update `HANDOFF.md`.
- When the task passes its test: tick it in `PLAN.md`, update `HANDOFF.md`, commit.

## Replying
At most three lines: what changed, test result, next step.
