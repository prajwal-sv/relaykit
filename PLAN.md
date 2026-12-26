# relaykit: project plan

(`relaykit` is a placeholder name.)

## Goal
When one AI coding agent runs out of tokens, the next one continues the same project without guessing.

## How it works
1. The agent keeps `HANDOFF.md` updated after every task.
2. `relaykit check` compares `HANDOFF.md` with Git and the test result.
3. `relaykit handoff` writes a short brief for the next agent.

## Tech stack
- Python 3.10+, standard library only (`argparse`, `subprocess`, `pathlib`, `unittest`)
- Git
- Command line only. No front end, database or server.
- Later: one LLM API call to investigate mismatches (the agentic part).

## File structure
```
relaykit/
  AGENTS.md          rules every agent follows
  CLAUDE.md          one line: @AGENTS.md
  PLAN.md            this file
  HANDOFF.md         current state, updated by agents
  README.md          install and use
  .gitignore         .relaykit/  test_log.txt  __pycache__/
  pyproject.toml     packaging
  relaykit/
    __init__.py
    __main__.py      starts the CLI
    cli.py           commands: setup, check, handoff
    gitinfo.py       changed files and recent commits
    checker.py       finds mismatches
    brief.py         builds the brief
  tests/
    test_all.py      every test; writes test_log.txt
```

## Commands
- `python -m relaykit setup`: creates missing `AGENTS.md`, `CLAUDE.md`, `HANDOFF.md`; never overwrites.
- `python -m relaykit check`: prints mismatches; exit code 1 if any.
- `python -m relaykit handoff`: writes `.relaykit/brief.md`, under 60 lines.

`check` and `handoff` accept `--test "command"` (default: `python tests/test_all.py`).

## Tasks
Do them in order. A task is done when its test passes and it is committed.

- [ ] 1. Skeleton: package, CLI with three commands, `.gitignore`, `git init`, `test_all.py` with logging. Test: `--help` lists the commands.
- [ ] 2. `setup`. Test: creates files; second run changes nothing.
- [ ] 3. `gitinfo.py`: modified, new and deleted files; last 5 commits. Test: temporary repo, including one with no commits.
- [ ] 4. `checker.py`. Flags: changed file not listed in HANDOFF; listed file with no change in Git or the last commit; "Tests: pass" but the test command fails. Test: one case each, plus a clean case.
- [ ] 5. `brief.py` and `handoff`: goal, current task, changed files, mismatches, next step. Test: contents and line limit.
- [ ] 6. README, `pyproject.toml`, try on a second small project.
- [ ] 7. Later: LLM step that reads mismatches and suggests the next action. Ask the user which API first.

## Explaining it in an interview
"Git shows what changed, the notes say what the agent meant to do, and the tests show whether it works. My tool compares all three before the next agent starts."
