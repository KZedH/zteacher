# zteacher

zteacher turns a project into a learning project. The learner arms
the teacher in a project. The agent of the project then writes a
syllabus, probes the learner, and makes a topic graph. Then it
gives one lesson for each node of the graph. The learner writes the lesson
code, and one check closes each node.

## Layout

- `docs/`: the doctrine. One file holds one doctrine: `syllabus.md`,
  `probe.md`, `graph.md`, `lesson.md`, and `voice.md`. Each document
  also gives the format of the course state file that it owns.
- `extension/`: the pi extension. `/teacher` arms or disarms the
  teacher. The `graph` and `progress` tools show the course state.
- `extension/skills/`: one skill for each step of a course. Each
  skill points to its doctrine document. The two hosts use these
  skills.
- `claude-mod/`: the Claude Code mod. `setup.py TARGET` arms the
  teacher in a project, and `teardown.py TARGET` disarms it.
- `examples/.zteacher/`: a sample course state.

## Doctrine rules

- One document holds each rule. A different document points to the
  rule. It does not write the rule again.
- A host loads the doctrine. A host does not write a rule of its own
  about the method of teaching. Thus a repair in one document repairs
  the two hosts.
- No file in `.zteacher/` names a host.
- The tools of the teacher make no network calls.

## Write a document

Each document passes the STE check with exit status 0:

```sh
python3 ~/.claude/skills/unslop/scripts/ste_check.py FILE --glossary GLOSSARY.md --keep
```

This applies to `docs/`, the skills, `claude-mod/segment.md`, and
this file. Read each source before you cite it, and cite its section.

## Workflow

1. Work in a worktree on a new branch:
   `git worktree add ../zteacher-<task> -b <task>`.
2. Operate `scripts/setup-hooks.sh` one time in the worktree. Each
   commit then operates the gate `scripts/check.sh`. The gate holds
   the STE check on the doctrine documents and AGENTS.md, the
   course state check on `examples/.zteacher/`, and the graph
   renderer check.
3. When the gate fails, correct the code and commit again.
4. Finish with the steps of the Merge queue section.

## Repo boundary

- Edit only the zteacher repo. Each worktree of zteacher counts as
  the same repo.
- For a change in a different repo, file a ticket in that repo with
  `xrepo file`. Then start a worker with `xrepo dispatch`, and wait
  with `xrepo wait`.
- A worker of an xrepo ticket in zteacher finishes with the steps of
  the Workflow section. Then it starts `xrepo done <id>`.
- The steps and the ticket contract are in
  `/Users/kenan/code/agents/docs/xrepo.md`.

## Operate the hosts

- pi: `pi -e <zteacher>/extension`, then `/teacher` in the project.
  The armed state is the marker file `.zteacher/armed` in the
  project. The two hosts read the same marker, and the course state
  stays after disarming.
- Claude Code: `<zteacher>/claude-mod/setup.py <project>`. Operate
  `setup.py` again after a change to `docs/voice.md`, because the
  segment holds a copy of its text.

## Merge queue

The merge queue (`zmerge`) moves `main`. `.zmerge.toml` holds its
config. Agents do not merge into `main`, and do not push `main`.

1. Do each task in a worktree on its own branch.
2. At the end of the task, rebase the branch onto `main`. `main`
   has no merge commits.
3. Commit, and start `zmerge mark` in the worktree. `mark` runs the
   gate, pushes the branch when `origin` exists, and marks it. The
   task is complete only when `mark` prints `ready`.
4. When `main` moves before the queue merges the branch, the queue
   sends one notification. Rebase the branch onto `main` in a new
   branch, and mark that branch. `mark` does not replace a pushed
   branch.

`zmerge status` shows the queue. `zmerge run`, `zmerge install`,
and `zmerge uninstall` are for the user only.
