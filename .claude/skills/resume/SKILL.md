---
name: resume
description: Pick up work that an earlier session saved with /wrap-up. Checks out the branch named in the argument, reads its .claude/handoff.md, confirms the recorded state, and continues from the next steps. Use when the user says to resume, continue, or pick up where they left off.
---

# Resume a work session

An earlier session ran `/wrap-up`. It pushed a branch holding the work and a
handoff file at `.claude/handoff.md`. This session has none of that
conversation, so the handoff, the plan, and the commits are the only record.

The argument is the branch to resume: `$ARGUMENTS`

## 1. Find the branch

If the argument names a branch, use it. The user naming it is their
permission for this session to keep working and pushing on it, in place of
the branch this session was given.

If there is no argument, look for branches that hold a handoff:

```bash
git fetch origin
for b in $(git for-each-ref --sort=-committerdate --format='%(refname:short)' refs/remotes/origin); do
  git cat-file -e "$b:.claude/handoff.md" 2>/dev/null && echo "$b"
done
```

Show the user what you found and ask which branch to resume. Do not push to
a branch the user has not named.

## 2. Check it out

```bash
git fetch origin <branch>
git status --short
```

If the working tree has changes, stop and ask the user. Otherwise:

```bash
git checkout -B <branch> FETCH_HEAD
git branch --set-upstream-to=origin/<branch>
```

If `origin/main` has moved on since the branch was last updated, do not merge
it yet. Mention it in the report. Merging `main` is the user's call.

## 3. Read the record

1. `.claude/handoff.md`
2. the plan it names, in full
3. `git log --oneline origin/main..HEAD`
4. the files named under "In progress"

If `.claude/handoff.md` is missing, say so, and rebuild what you can from the
plan and the commit log.

## 4. Confirm the recorded state

A new container may not have the package installed. Install it if needed:

```bash
python -c "import call_report" 2>/dev/null || pip install -e ".[dev]"
```

Then run the same quick checks the handoff recorded:

```bash
ruff check .
ruff format --check .
mypy
pytest -m "not slow" -q
```

Compare the results with "State of checks". Any difference is worth telling
the user about.

## 5. Report, then continue

Tell the user, briefly:

- which branch and issue you resumed,
- what is done and what is in progress,
- whether the checks match the handoff,
- the open questions from the handoff.

If an open question blocks the next step, ask it and wait. Otherwise start on
the first item under "Next steps".

## While the work continues

Leave `.claude/handoff.md` in place. The next `/wrap-up` overwrites it.

When the work is finished and before a pull request is opened, delete the
file in its own commit so it never reaches `main`:

```bash
git rm .claude/handoff.md
git commit -m "[MNT] Remove the session handoff (#<N>)"
```
