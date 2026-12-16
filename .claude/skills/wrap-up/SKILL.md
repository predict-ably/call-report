---
name: wrap-up
description: Save the state of the current work so a new session can pick it up. Commits all work in progress, writes .claude/handoff.md, pushes the branch, and prints the line to paste into the next session. Use when the user says to wrap up, hand off, or save their place, for example because they are close to their usage limit.
---

# Wrap up a work session

The user is likely close to their usage limit. Be quick and cheap. Do not fix
failures, start new work, or run the slow test suite. The goal is to save the
work and record its state so the next session (started with `/resume`) loses
nothing.

The container is deleted when the session ends. Anything not pushed is lost.

## 1. Gather the facts

```bash
git rev-parse --abbrev-ref HEAD
git status --short
git log --oneline origin/main..HEAD
```

Work out from the branch name, the conversation, and `plans/`:

- the issue number and title,
- the plan file, if there is one,
- what was finished, what is half done, and what comes next.

## 2. Run the quick checks

Run these and record each result. Do not try to fix anything.

```bash
ruff check .
ruff format --check .
mypy
pytest -m "not slow" -q
```

If a command fails because the package is not installed, record that and
move on.

## 3. Write `.claude/handoff.md`

Overwrite the file if it exists. Use this layout and keep every section. A
section with nothing to say holds "None."

```markdown
# Handoff: issue #<N>, <issue title>

Branch: <branch name>
Plan: <path to plan, or None.>
Updated: <YYYY-MM-DD>

## Done

- <finished item, with the commit or file it is in>

## In progress

- <what is half done, where it is, and what state it is in>

## Next steps

1. <the first thing the next session should do, concrete enough to start on>

## State of checks

- ruff check: <pass or the failures>
- ruff format: <pass or the files>
- mypy: <pass or the errors>
- pytest -m "not slow": <pass, or the failing tests and whether they are expected>
- pre-commit: <pass, or the hooks that failed on the last commit>

## Decisions made

- <decision and the reason for it, so the next session does not reopen it>

## Open questions for the user

- <question that blocks or shapes the next steps>
```

"Decisions made" and "Open questions" matter most. They hold reasoning that
the commits do not. Write for a reader who has none of this conversation.

## 4. Commit

Look at `git status --short` before staging. Never stage secrets (`.env`,
`.claude/settings.local.json`, credentials) or large scratch files.

```bash
git add -A
pre-commit run
```

If the hooks change files (ruff fixes, end-of-file fixes), stage the changes
and run `pre-commit run` again. If hooks still fail, record which ones under
"State of checks" in the handoff, stage it again, and commit with
`--no-verify`. Otherwise commit normally.

Use the repo's commit format with `WIP` in the summary. The tag fits the work
(`ENH`, `BUG`, `DOC`, `TST`, `MNT`, or `PLAN`).

```text
[ENH] WIP: <short summary> (#<N>)

<one or two sentences on where the work stands>
```

Pull requests are squash merged, so a work in progress commit never reaches
`main` by itself.

## 5. Push

```bash
git push -u origin <branch>
```

Retry network errors up to 4 times with backoff. If the push is rejected
because the remote has commits this branch lacks, run
`git fetch origin <branch> && git merge --no-edit FETCH_HEAD` and push again.
Never force push.

Do not open a pull request.

## 6. Report

Tell the user, briefly:

- what was committed and pushed,
- the state of the checks,
- the line to paste as the first message of the next session:

```text
/resume <branch>
```

Naming the branch in that message is what lets the new session push to it.
