# Project rules for Claude

## What this is

MicroStrategyIServerScripts is a set of Python scripts that control a MicroStrategy Intelligence
Server through its `mstrctl` command line: show the state and version, start, stop, terminate and
restart it. There is no package and no build step. `README.md` is the user documentation.

- `isstate.py`, `isversion.py`, `isstart.py`, `isstop.py`, `isterminate.py`, `isrestart.py`: one
  script per action, each shells out to `/bi/MSTR/bin/mstrctl` and parses the output.
- `Bash.bashrc`: the alias block the readme asks the user to add, so the scripts can be called by
  short name.
- `requirements.txt` is empty, the scripts use the standard library only.

## Running it

```bash
python isstate.py
```

Deploy by copying the scripts to the server, as the readme describes.

## Known quirks

- **These scripts are Python 2.** They use `import commands` and `print` statements, and the readme
  says they were written and tested in Python 2.6.8. `commands` does not exist in Python 3, so they
  do not run there unchanged. That is the documented state, do not quietly port them to Python 3
  unless that is the actual task, and if you do, say so in the changelog.
- **The server path `/bi/MSTR/bin/mstrctl` is hard coded** and specific to the target environment.

## Releasing

1. Make the change.
2. Add an entry at the top of `Changelog.md` in the existing format:
   `* **Version 1.0.2.0 (2026-12-18)** : Short description.`
3. Commit that.
4. Tag the commit with the plain version number, no `v` prefix (`1.0.2`, `1.0.1`, ...). The existing
   tags are lightweight tags, create new ones the same way.
5. Push the commits and the tag.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release tags sit on exact commits, so rewriting history moves the ground under a tag. Keep the
  history append-only.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Code comments and comments in project or configuration files are **English**, regardless of the
  language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages, code comments nor documentation.
  Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and configuration keys
  stay unchanged where umlauts are technically undesirable.
