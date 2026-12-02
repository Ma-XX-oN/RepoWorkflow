# Workflow in a Nutshell - Preliminary Feature Testing <!-- omit from toc -->

This document records the tests run to confirm platform behaviour that
[Workflow in a Nutshell](Workflow_in_a_Nutshell.md) relies on, so that
they don't need repeating. Each test gives what it checks, the Nutshell rule
that depends on it, where and when it ran, the exact files and commands, the
results and the conclusion. The files are reproduced in full so a test can be
rerun.

It also keeps design text removed from the Nutshell after a test showed it
could not work, so that the reasoning isn't lost.

The rules the GitHub tracker adapter follows, based on the tracker tests here,
are in [TRACKER_GITHUB.md](TRACKER_GITHUB.md).

- [Git: Merge Driver Working Directory and Shared Configuration](#git-merge-driver-working-directory-and-shared-configuration)
- [Git: Stash Restore of Staged Changes](#git-stash-restore-of-staged-changes)
- [Git: Recomputing a Merge's Conflicts With `merge-tree`](#git-recomputing-a-merges-conflicts-with-merge-tree)
- [Git: Blame After a Conflicted Merge and a Cherry-Pick](#git-blame-after-a-conflicted-merge-and-a-cherry-pick)
- [Git: Whitespace-Insensitive Diff vs Token Comparison](#git-whitespace-insensitive-diff-vs-token-comparison)
- [Git: Finding the Ticket That Brought a Commit In](#git-finding-the-ticket-that-brought-a-commit-in)
- [Git: Hiding RWF Commits From a Log Graph](#git-hiding-rwf-commits-from-a-log-graph)
- [Ticket Records: Storage in the Code vs on `rwf/UMBRELLA-main`](#ticket-records-storage-in-the-code-vs-on-rwfumbrella-main)
- [GitHub: Delayed Execution With an Environment Wait Timer](#github-delayed-execution-with-an-environment-wait-timer)
- [GitHub: Wait Timer on a Free Private Repository](#github-wait-timer-on-a-free-private-repository)
- [GitHub: Billing of a Sleeping Job](#github-billing-of-a-sleeping-job)
- [GitHub: One-Shot Scheduled Workflow Committed by CI](#github-one-shot-scheduled-workflow-committed-by-ci)
- [ChatGPT: Agent-Scheduled Manual-Test Timeout](#chatgpt-agent-scheduled-manual-test-timeout)
- [GitHub: Tracker API Batching and Limits](#github-tracker-api-batching-and-limits)
- [GitHub: Content Limits for Changes and for CI](#github-content-limits-for-changes-and-for-ci)
- [GitHub: Ticket Links in Headings](#github-ticket-links-in-headings)
- [GitHub: CMD Branch Execution](#github-cmd-branch-execution)
- [Ticket Records: CSV Parse Time by Size](#ticket-records-csv-parse-time-by-size)
- [Superseded Design: One-Shot Delayed Execution on `main`](#superseded-design-one-shot-delayed-execution-on-main)

## Git: Merge Driver Working Directory and Shared Configuration

**Checks:** from which directory Git runs a custom merge driver, including
when the merge is started from a subdirectory, and whether a linked worktree
sees the clone's merge driver configuration.

**Nutshell rule:** [Merge Drivers](Workflow_in_a_Nutshell.md#merge-drivers):
the driver command `RepoWorkflow/rwf merge-driver …` is relative to the top of
the worktree, and registering the driver once per clone covers its worktrees.

**Ran:** locally, Git 2.49.0.windows.1, on 2026-11-26.

**Script** (`C:/tmp/merge-driver-cwd/test.sh`):

```sh
#!/bin/sh
# Check which working directory Git uses when it runs a custom merge driver,
# including when the merge is started from a subdirectory.
set -e
R=/c/tmp/merge-driver-cwd/repo
rm -rf "$R"
git init -q -b main "$R"
cd "$R"
git config user.name test
git config user.email t@t
mkdir -p tools sub
cat > tools/driver.sh <<'EOF'
#!/bin/sh
echo "cwd=$(pwd)" >> /c/tmp/merge-driver-cwd/driver.log
echo "args=$*" >> /c/tmp/merge-driver-cwd/driver.log
cat "$3" >> "$2"
exit 0
EOF
chmod +x tools/driver.sh
echo 'data.txt merge=probe' > .gitattributes
git config merge.probe.driver 'tools/driver.sh %O %A %B %P'
echo base > data.txt
git add -A
git commit -qm base
git switch -qc other
echo theirs >> data.txt
git commit -qam theirs
git switch -q main
echo ours >> data.txt
git commit -qam ours
rm -f /c/tmp/merge-driver-cwd/driver.log
cd sub
git merge -q --no-edit other
cd ..
echo "--- driver log:"
cat /c/tmp/merge-driver-cwd/driver.log
echo "--- worktree top: $(pwd)"
echo "--- merged data.txt:"
cat data.txt
```

Then, for the shared configuration:

```sh
git -C /c/tmp/merge-driver-cwd/repo worktree add -q /c/tmp/merge-driver-cwd/wt -b wt-check
git -C /c/tmp/merge-driver-cwd/wt config --get merge.probe.driver
```

**Results:**

```text
--- driver log:
cwd=/c/tmp/merge-driver-cwd/repo
args=.merge_file_uhzVI2 .merge_file_9ULTMf .merge_file_YDJ31j data.txt
--- worktree top: /c/tmp/merge-driver-cwd/repo
```

The linked worktree printed `tools/driver.sh %O %A %B %P`.

**Conclusion:** Git runs the driver from the top of the worktree even when the
merge starts in a subdirectory, and passes `%P` as the path within the
repository. Linked worktrees share the clone's `.git/config`, so one
registration covers them all.

## Git: Stash Restore of Staged Changes

**Checks:** whether `git stash pop` restores the difference between staged and
unstaged changes.

**Nutshell rule:** [Pausing a Ticket](Workflow_in_a_Nutshell.md#pausing-a-ticket):
`pause` and `abort` store staged and unstaged work in separate `RWF-STAGED`
and `RWF-UNSTAGED` commits rather than relying on a plain stash, and suggest
`git stash` only as an alternative.

**Ran:** locally, Git 2.49.0.windows.1, on 2026-11-26.

**Script** (`C:/tmp/stash-test/test.sh`):

```sh
#!/bin/sh
# Show how git stash pop restores staged, unstaged and untracked changes,
# with and without --index.
set -e
R=/c/tmp/stash-test/repo
rm -rf "$R"
git init -q -b main "$R"
cd "$R"
git config user.name t
git config user.email t@t
printf 'a\n' > staged.txt
printf 'b\n' > unstaged.txt
git add -A
git commit -qm base

setup() {
  printf 'a2\n' > staged.txt
  git add staged.txt
  printf 'b2\n' > unstaged.txt
  printf 'c\n' > untracked.txt
  echo "before stash:"; git status --short
  git stash push -q -u
}

setup
git stash pop -q
echo "after 'git stash pop':"; git status --short
git checkout -q -- . && git reset -q --hard && git clean -qfd

setup
git stash pop -q --index
echo "after 'git stash pop --index':"; git status --short
```

**Results:**

```text
before stash:
M  staged.txt
 M unstaged.txt
?? untracked.txt
after 'git stash pop':
 M staged.txt
 M unstaged.txt
?? untracked.txt
before stash:
M  staged.txt
 M unstaged.txt
?? untracked.txt
after 'git stash pop --index':
M  staged.txt
 M unstaged.txt
?? untracked.txt
```

**Conclusion:** a plain `git stash pop` restores staged changes as unstaged
(`M ` becomes ` M`). Only `--index` restores the staged state. RWF therefore
records the two separately instead of depending on the user remembering
`--index`.

## Git: Recomputing a Merge's Conflicts With `merge-tree`

**Checks:** whether Git can tell, after the fact, that an existing merge
commit needed conflict resolution, without touching the worktree.

**Nutshell rule:** [Running Tests](Workflow_in_a_Nutshell.md#running-tests),
step 1.2 of `version for-test`: a PRELIM merge that needed conflict resolution
gets `R+=1, S=1`, detected with
`git merge-tree --write-tree <merge>^1 <merge>^2`.

**Ran:** locally, Git 2.49.0.windows.1, on 2026-11-26. `--write-tree` needs
Git 2.38 or later.

**Script** (`C:/tmp/merge-tree-test/test.sh`):

```sh
#!/bin/sh
# Check whether "git merge-tree --write-tree" reports a conflict for the two
# parents of an existing merge commit, after the conflict has been resolved,
# and reports none for a merge that was clean.
set -e
R=/c/tmp/merge-tree-test/repo
rm -rf "$R"
git init -q -b main "$R"
cd "$R"
git config user.name t
git config user.email t@t
printf 'a\n' > f.txt
git add -A
git commit -qm base
git switch -qc side
printf 'side\n' > f.txt
git commit -qam side

git switch -qc conflicted main
printf 'main\n' > f.txt
git commit -qam main
git merge -q side 2>/dev/null || true
printf 'resolved\n' > f.txt
git add f.txt
git commit -qm "merge side (resolved)"
echo "--- resolved conflicted merge, recomputed:"
if git merge-tree --write-tree HEAD^1 HEAD^2 >/dev/null; then echo "exit 0 (clean)"; else echo "exit $? (conflict)"; fi

git switch -qc cleanmerge main
printf 'b\n' > g.txt
git add g.txt
git commit -qm other
git merge -q --no-edit side
echo "--- clean merge, recomputed:"
if git merge-tree --write-tree HEAD^1 HEAD^2 >/dev/null; then echo "exit 0 (clean)"; else echo "exit $? (conflict)"; fi
```

**Results:**

```text
--- resolved conflicted merge, recomputed:
exit 1 (conflict)
--- clean merge, recomputed:
exit 0 (clean)
```

**Conclusion:** recomputing a merge from its two parents reports the original
conflict even after it was resolved and committed, and reports none for a
clean merge. A merge that applied cleanly but was edited before committing is
not detected; RWF's automated merges leave no chance for such edits.

## Git: Blame After a Conflicted Merge and a Cherry-Pick

**Checks:** what `git blame` reports for lines after a merge that needed
conflict resolution, and for a line brought in by `git cherry-pick`. This
decides whether blame can lead from a line to the ticket that owns it.

**Nutshell rule:** none yet. It supports two proposals still being discussed:
a dependency map built from per-test coverage and blame, and experiment
tickets whose commits may be cherry-picked but never merged.

**Ran:** locally, Git 2.49.0.windows.1, on 2026-11-28 at 18:44 UTC.

**Script** (`C:/tmp/blame-merge-test/run.sh`):

```sh
#!/bin/sh
# Show what git blame reports for lines after a conflicted merge and a
# cherry-pick: parent-1 lines, parent-2 lines, resolution lines.
set -e
cd "$(dirname "$0")"
rm -rf repo
git init -q -b main repo
cd repo
git config user.name t
git config user.email t@t
printf 'a\nb\nc\n' > f.txt
git add f.txt
git commit -q -m "base"
git checkout -q -b issue
printf 'a\nISSUE\nc\nissue-only\n' > f.txt
git commit -q -am "issue change"
git checkout -q -b experiment main
printf 'exp\n' > e.txt
git add e.txt
git commit -q -m "experiment line"
git checkout -q main
printf 'a\nMAIN\nc\n' > f.txt
git commit -q -am "main change"
git merge -q issue -m "merge issue" || true
printf 'a\nRESOLVED\nc\nissue-only\n' > f.txt
git add f.txt
git commit -q -m "merge issue (resolved)"
git cherry-pick -x experiment >/dev/null
echo "--- log"
git log --oneline --graph --all
echo "--- blame f.txt"
git blame -s f.txt
echo "--- blame e.txt (cherry-picked)"
git blame -s e.txt
git log -1 --format=%B
```

**Results** (Git's conflict messages omitted):

```text
--- log
* 2d69174 experiment line
*   dc87e70 merge issue (resolved)
|\
| * bdc9578 issue change
* | bbbf334 main change
|/
| * fb3d9df experiment line
|/
* 78e2fe7 base
--- blame f.txt
^78e2fe7 1) a
dc87e706 2) RESOLVED
^78e2fe7 3) c
bdc9578c 4) issue-only
--- blame e.txt (cherry-picked)
2d69174a 1) exp
experiment line

(cherry picked from commit fb3d9dfc87e0236995ec3967b357924d12896894)
```

**Conclusion:** after a merge, a line taken unchanged from either parent is
blamed on that parent's commit (`a` and `c` on the base, `issue-only` on the
issue branch). Only a line that matches neither parent, such as a conflict
resolution, is blamed on the merge commit itself. In RWF that is the ticket's
own landing merge, so blame still leads to the right ticket. A cherry-pick
creates a new commit with a new SHA on the receiving branch, and blame points
at that commit, not at the original: cherry-picking from an experiment does
not attribute lines to the experiment. `-x` keeps the original commit's ID in
the message, recording the source without affecting blame.

## Git: Whitespace-Insensitive Diff vs Token Comparison

**Checks:** whether `git diff -w` can verify that a commit only reformats
code, and whether comparing token streams can instead.

**Nutshell rule:** none yet. It supports the proposed `RWF-REFORMAT` commits,
checked by a `.rwf/repo/normalize [--lang <language>] <file>` adapter that
prints a file's meaningful content for comparison before and after.

**Ran:** locally, Git 2.49.0.windows.1 and Python 3.13.1, on 2026-11-28 at
18:57 UTC.

**Whitespace-insensitive diff.** `a.py` and `b.py` differ only in that `b = 3`
has been moved out of the `if` block, which changes behaviour:

```sh
printf 'if x:\n  a = 1\n  b = 3\n' > C:/tmp/reformat-check/a.py
printf 'if x:\n  a = 1\nb = 3\n' > C:/tmp/reformat-check/b.py
git diff --no-index -w --stat C:/tmp/reformat-check/a.py C:/tmp/reformat-check/b.py
```

The diff printed nothing: `-w` reports the two files as the same.

**Token comparison** (`C:/tmp/reformat-check/tokens.py`):

```python
"""Compare Python sources by token stream, ignoring layout and comments.

Shows that a backslash continuation and a comment change compare equal, while
an indentation change, which `git diff -w` ignores, does not.
"""
import io
import tokenize

SKIP = {tokenize.COMMENT, tokenize.NL}


def tokens(src):
  """Return the source's tokens without comments or non-logical newlines."""
  return [(t.type, t.string) for t in
          tokenize.generate_tokens(io.StringIO(src).readline)
          if t.type not in SKIP]


BASE = "if x:\n  a = 1 + 2\n  b = 3\n"
CASES = {
  "backslash continuation": "if x:\n  a = 1 + \\\n      2\n  b = 3\n",
  "comment added": "if x:  # check\n  a = 1 + 2\n  b = 3\n",
  "indentation changed": "if x:\n  a = 1 + 2\nb = 3\n",
}

for name, src in CASES.items():
  print(f"{name}: {'same' if tokens(src) == tokens(BASE) else 'DIFFERENT'}")
```

**Results:**

```text
backslash continuation: same
comment added: same
indentation changed: DIFFERENT
```

**Conclusion:** `git diff -w` cannot verify a reformat: it misses an
indentation change that alters Python's behaviour, and it would also reject
reformats that re-wrap lines. Comparing token streams works for Python: a `\`
continuation and a comment compare equal, while indentation still counts
because `tokenize` turns it into `INDENT` and `DEDENT` tokens. The check
depends on the language, so it needs a per-language adapter. This test
dropped every comment; the proposal keeps comments that a tool treats as
instructions, such as `# type: ignore`.

## Git: Finding the Ticket That Brought a Commit In

**Checks:** whether a commit, found for example with `git blame`, can be traced
to the ticket whose landing brought it into a branch, through PRELIMs and
nested umbrellas; whether Git's default merge messages or RWF's version tags
identify the landing merges; which is faster; and what deleting a branch's
name removes.

**Nutshell rule:** none yet. It supports the proposed dependency map, which
needs the owning ticket of each line a test runs.

**Ran:** locally, Git 2.49.0.windows.1, on 2026-11-28 between 19:12 and 19:38
UTC, in four steps.

### Through a Nested Umbrella

`C:/tmp/ticket-lookup-test/run.sh` merged two children directly into an
umbrella, with a conflict, and the umbrella into `main`, with invented merge
messages. Walking `main`'s first-parent history to the merge that brought a
commit in, then repeating along that merge's second parent, found the right
child for the child's commit, its conflict resolution and the sibling's line,
and no ticket for a commit made directly on `main`.

A first attempt, `git rev-list --ancestry-path --first-parent <commit>^..<branch>`,
printed nothing: with `--first-parent`, Git never walks down to the
side-branch commit, so it cannot work out the ancestry path. The walk below
checks `git merge-base --is-ancestor` for each first-parent commit instead.

### Through PRELIMs: Merge Messages vs Tags

`C:/tmp/ticket-lookup-test/prelim.sh` added PRELIMs, still with invented
messages, and showed that the path alternates between PRELIM merges and
landing merges: the owner is the ticket of the last landing merge passed.
`prelim2.sh` then used only what RWF already produces: RWF-style branch names,
Git's default merge messages, and version tags as
[Done](Workflow_in_a_Nutshell.md#done) defines them. Ticket 9 also has a
passing tag on its issue branch, on the second parent of a PRELIM merge, to
check that the tag method does not mistake that merge for a landing.

**Script** (`C:/tmp/ticket-lookup-test/prelim2.sh`):

```sh
#!/bin/sh
# Find which ticket owns a commit when every landing goes through a PRELIM,
# using only what RWF already produces, in two ways:
#   by message: Git's default merge messages, which name the merged branch;
#   by tag:     a landing merge carries the parent's new version tag, and its
#               second parent carries the passing run's tag naming the ticket.
#
# History, following the Nutshell's PRELIM rules (the parent is always the
# first parent):
#   - umbrella 5 (issue.5.0--stack) branches from main; tickets 8 and 9 branch
#     from it;
#   - 8 lands first (its PRELIM needs no merge);
#   - 9 passes on its issue branch, then its PRELIM starts at umbrella 5's new
#     tip and merges 9 in, with a conflict; the PRELIM fails, gets a fix,
#     passes and lands;
#   - main moves; 5's PRELIM starts at main's tip, merges umbrella 5 in,
#     passes and lands on main.
set -e
cd "$(dirname "$0")"
rm -rf prelim2-repo
git init -q -b main prelim2-repo
cd prelim2-repo
git config user.name t
git config user.email t@t
git config merge.conflictStyle merge

printf 'a\nb\nc\n' > f.txt
git add f.txt
git commit -q -m "base"
git tag v4.0.0

git checkout -q -b issue.5.0--stack
git commit -q --allow-empty -m "identity: issue 5"

git checkout -q -b issue.8.0--push
printf 'a\nEIGHT\nc\n' > f.txt
git commit -q -am "8: change"
git tag v4.0.0-issue.8.0.0.0
git checkout -q -b PRELIM-issue.8.0.0.0
git checkout -q issue.5.0--stack
git merge -q --no-ff --no-edit PRELIM-issue.8.0.0.0
git tag v4.0.0-issue.5.0.0.0

git checkout -q -b issue.9.0--pop issue.5.0--stack~1
printf 'a\nNINE\nc\n' > f.txt
git commit -q -am "9: change"
NINE=$(git rev-parse HEAD)
git tag v4.0.0-issue.9.0.0.0

git checkout -q -b PRELIM-issue.9.0.0.1 issue.5.0--stack
git merge -q --no-edit issue.9.0--pop 2>/dev/null || true
printf 'a\nEIGHT+NINE\nc\n' > f.txt
git add f.txt
git commit -q --no-edit
RESOLVE=$(git rev-parse HEAD)
git commit -q --allow-empty -m "RWF-VERSION"
git tag v4.0.0-issue.9.0.1.1-CI-FAIL
printf 'a\nEIGHT+NINE\nc\nnine-fix\n' > f.txt
git commit -q -am "9: fix on PRELIM"
FIX=$(git rev-parse HEAD)
git commit -q --allow-empty -m "RWF-VERSION"
git tag v4.0.0-issue.9.0.2.1
git checkout -q issue.5.0--stack
git merge -q --no-ff --no-edit PRELIM-issue.9.0.0.1
git tag v4.0.0-issue.5.0.1.0

git checkout -q main
printf 'main-only\n' > g.txt
git add g.txt
git commit -q -m "unrelated main change"
MAIN=$(git rev-parse HEAD)
git tag v4.0.1

git checkout -q -b PRELIM-issue.5.0.1.1 main
git merge -q --no-ff --no-edit issue.5.0--stack
git commit -q --allow-empty -m "RWF-VERSION"
git tag v4.0.1-issue.5.0.1.1
git checkout -q main
git merge -q --no-ff --no-edit PRELIM-issue.5.0.1.1
git tag v4.1.0

# Print the commit on <branch>'s first-parent history that brought <commit>
# in: the first one, walking back, whose first parent does not contain it.
landing() {
  for m in $(git rev-list --first-parent "$2"); do
    if ! git rev-parse -q --verify "$m^1" >/dev/null ||
       ! git merge-base --is-ancestor "$1" "$m^1"; then
      echo "$m"
      return
    fi
  done
}

# Print the ticket a landing merge landed, or nothing if <merge> isn't one.
landed_by_message() {
  git log -1 --format=%s "$1" |
    sed -n "s/^Merge branch 'PRELIM-issue\.\([0-9A-Z.]*\)\.[0-9]*\.[0-9]*\.[0-9]*\(-[^']*\)\{0,1\}'.*/\1/p"
}

# A landing merge is tagged with the parent's version (a passing tag: no
# -CI-FAIL / -CI-SKIP-FAIL); the ticket is in its second parent's passing tag.
passing_tags() {
  git tag --points-at "$1" | grep -E '^v[0-9]+\.[0-9]+\.[0-9]+(-issue\.[0-9A-Z.]+)?(-CI-SKIP)?$'
}
landed_by_tag() {
  [ -n "$(passing_tags "$1")" ] || return 0
  git rev-parse -q --verify "$1^2" >/dev/null || return 0
  passing_tags "$1^2" |
    sed -n 's/^v[0-9.]*-issue\.\([0-9A-Z.]*\)\.[0-9]*\.[0-9]*\.[0-9]*\(-CI-SKIP\)\{0,1\}$/\1/p' |
    head -n 1
}

# Follow landings into each merge's second parent until the commit itself is
# reached. The owner is the ticket of the last landing merge passed.
owner() {
  method=$1
  commit=$2
  branch=$3
  who="none (made directly on $3)"
  path=""
  while :; do
    m=$(landing "$commit" "$branch")
    t=$("landed_by_$method" "$m")
    path="$path $(git rev-parse --short "$m")${t:+[$t]}"
    [ -n "$t" ] && who=$t
    [ "$m" = "$commit" ] && break
    branch="$m^2"
  done
  echo "  $method:$path => owner: $who"
}

check() {
  echo "--- $1"
  owner message "$2" main
  owner tag "$2" main
}

echo "--- graph"
git log --oneline --graph --decorate=short --all
check "9's own commit" "$NINE"
check "conflict resolution in 9's PRELIM merge" "$RESOLVE"
check "fix made on 9's PRELIM" "$FIX"
check "a commit made directly on main" "$MAIN"
```

**Results** (Git's conflict messages omitted; `[n]` marks a landing merge and
the ticket it landed):

```text
--- graph
*   bee0d45 (HEAD -> main, tag: v4.1.0) Merge branch 'PRELIM-issue.5.0.1.1'
|\
| * bd7535d (tag: v4.0.1-issue.5.0.1.1, PRELIM-issue.5.0.1.1) RWF-VERSION
| * f62c289 Merge branch 'issue.5.0--stack' into PRELIM-issue.5.0.1.1
|/|
| *   bee8500 (tag: v4.0.0-issue.5.0.1.0, issue.5.0--stack) Merge branch 'PRELIM-issue.9.0.0.1' into issue.5.0--stack
| |\
| | * 41c2251 (tag: v4.0.0-issue.9.0.2.1, PRELIM-issue.9.0.0.1) RWF-VERSION
| | * 573c4fb 9: fix on PRELIM
| | * 9d17dfe (tag: v4.0.0-issue.9.0.1.1-CI-FAIL) RWF-VERSION
| | * 70d6103 Merge branch 'issue.9.0--pop' into PRELIM-issue.9.0.0.1
| |/|
| | * 55b66f6 (tag: v4.0.0-issue.9.0.0.0, issue.9.0--pop) 9: change
| * |   2963583 (tag: v4.0.0-issue.5.0.0.0) Merge branch 'PRELIM-issue.8.0.0.0' into issue.5.0--stack
| |\ \
| | |/
| |/|
| | * e1b719a (tag: v4.0.0-issue.8.0.0.0, issue.8.0--push, PRELIM-issue.8.0.0.0) 8: change
| |/
| * e518add identity: issue 5
* | ff8e64d (tag: v4.0.1) unrelated main change
|/
* 8642bc1 (tag: v4.0.0) base
--- 9's own commit
  message: bee0d45[5] f62c289 bee8500[9] 70d6103 55b66f6 => owner: 9
  tag: bee0d45[5] f62c289 bee8500[9] 70d6103 55b66f6 => owner: 9
--- conflict resolution in 9's PRELIM merge
  message: bee0d45[5] f62c289 bee8500[9] 70d6103 => owner: 9
  tag: bee0d45[5] f62c289 bee8500[9] 70d6103 => owner: 9
--- fix made on 9's PRELIM
  message: bee0d45[5] f62c289 bee8500[9] 573c4fb => owner: 9
  tag: bee0d45[5] f62c289 bee8500[9] 573c4fb => owner: 9
--- a commit made directly on main
  message: ff8e64d => owner: none (made directly on main)
  tag: ff8e64d => owner: none (made directly on main)
```

Both methods find the same owner in every case. By message, a landing merge's
subject starts with `Merge branch 'PRELIM-issue.<ticket-id>.…'`; a PRELIM
merge names the issue or umbrella branch it merges in instead. On `main`, Git
leaves out "into main". By tag, a landing merge carries a passing version tag
and its second parent's passing tag names the ticket; a PRELIM merge is never
tagged itself.

### Speed of the Two Methods

**Script** (`C:/tmp/ticket-lookup-test/bench.sh`, run on `prelim2.sh`'s
repository, to which it adds 5,000 tags):

```sh
#!/bin/sh
# Time the two ways of recognising a landing merge in prelim2-repo: reading
# the merge's message vs reading the tags on it and its second parent. Runs
# each 100 times, then again after adding 5,000 unrelated tags, since
# `git tag --points-at` reads every tag.
set -e
cd "$(dirname "$0")/prelim2-repo"
M=$(git rev-parse 'issue.5.0--stack')

by_message() {
  git log -1 --format=%s "$M" >/dev/null
}
by_tag() {
  git tag --points-at "$M" >/dev/null
  git tag --points-at "$M^2" >/dev/null
}

bench() {
  for f in by_message by_tag; do
    start=$(date +%s%N)
    i=0
    while [ $i -lt 100 ]; do "$f"; i=$((i + 1)); done
    end=$(date +%s%N)
    echo "  $f: $(( (end - start) / 100000 )) us per lookup"
  done
}

echo "--- $(git tag | wc -l) tags"
bench
BASE=$(git rev-parse "$M^1")
i=0
while [ $i -lt 5000 ]; do
  echo "create refs/tags/bench-$i $BASE"
  i=$((i + 1))
done | git update-ref --stdin
echo "--- $(git tag | wc -l) tags (loose)"
bench
git pack-refs --all
echo "--- $(git tag | wc -l) tags (packed)"
bench
```

**Results:**

```text
--- 10 tags
  by_message: 61656 us per lookup
  by_tag: 124774 us per lookup
--- 5010 tags (loose)
  by_message: 60716 us per lookup
  by_tag: 902788 us per lookup
--- 5010 tags (packed)
  by_message: 64014 us per lookup
  by_tag: 128075 us per lookup
```

Almost all of the 62 ms is starting a `git` process on Windows: the message
method needs one call per landing merge, the tag method two. With thousands
of loose tags, `git tag --points-at` is about 7× slower, because it reads every
tag; packing the refs (`git pack-refs`, also done by `git gc`) restores it. An
implementation that reads all tags once (`git for-each-ref`) and all messages
once (`git log`) turns each lookup into a table lookup for either method.

### Deleting a Branch's Name

On a clone of `prelim2.sh`'s repository, `git log --graph --oneline --decorate
--decorate-refs=refs/heads main` before and after
`git branch -D PRELIM-issue.9.0.0.1` differed only in one label:

```text
before:  | | * 41c2251 (PRELIM-issue.9.0.0.1) RWF-VERSION
after:   | | * 41c2251 RWF-VERSION
```

`git cat-file -p` on the landing merge shows what a merge commit stores: its
tree, its two parents' IDs, author, committer and message, with no branch
names. The PRELIM's name survives only in the default message:

```text
tree 902c9223ac71c076b3f18e46651d9cc111685f38
parent 296358378f83fd6baa344777d3bf80b3b10adcd2
parent 41c2251f17ce51480981525783376ec1182f097d
author t <t@t> 1795893985 -0500
committer t <t@t> 1795893985 -0500

Merge branch 'PRELIM-issue.9.0.0.1' into issue.5.0--stack
```

**Conclusion:** a commit can be traced to its owning ticket through PRELIMs
and nested umbrellas by walking first-parent histories down through each
merge's second parent; the owner is the ticket of the last landing merge
passed. Git's default merge messages identify landing merges and their
tickets, as long as RWF never replaces them; version tags do too, as long as
they are fetched and kept. The message never changes once committed, needs
one Git call instead of two, and does not depend on tags. Deleting a branch
deletes only its name: commits reachable from a merge stay, and the graph
keeps its shape. Commits that nothing merged, such as an experiment's or an
abandoned ticket's, are reachable only through their branch's name; deleting
it orphans them, and `git gc` eventually removes them.

## Git: Hiding RWF Commits From a Log Graph

**Checks:** whether `git log --graph` can be shown without RWF's own commits
(`RWF-BRANCH`, `RWF-VERSION`, `RWF-EVIDENCE`, `RWF-TICKETS`, …) while the
graph stays connected and Git's edge colours stay correct, for any format,
and with chosen kinds of RWF commit kept visible.

**Nutshell rule:** none yet. It is the prototype of a proposed `rwf log`
command. The prototype is in Perl; `rwf log` itself is to be written in
Python.

**Ran:** locally, Git 2.49.0.windows.1 and Perl from Git for Windows, on
2026-11-30 around 07:00 UTC, on a repository rebuilt from the
[Done](Workflow_in_a_Nutshell.md#done) section's longer example (ticket 9 in
umbrella 5, with sibling tickets 6, 7, 8 and 10 and a buffer umbrella 1).

### What Doesn't Work

- **`git log --graph --invert-grep --grep='^RWF-[A-Z]+:'`.** `--grep` only
  decides which commits are printed. Git still draws edges from each commit's
  real parents and, unlike path filtering, doesn't rewrite parents for
  commits removed by `--grep`, so edges to hidden parents disappear and the
  merge connectors (`|\`, `|/`) break.
- **Filtering the rendered lines.** Deleting the lines of hidden commits keeps
  the graph only where a line has vertical edges alone; a line that also
  carries diagonal edges (`/`, `\`) for other lanes has to be kept as graph
  only. The graph then stays connected, but Git colours each edge from the
  node it leaves, so an edge that passed through a hidden node changes colour
  there. Recolouring Git's output after the fact never covered every case.

### What Works: Temporary Grafts

The hidden commits are removed from the history Git sees, so Git lays out and
colours a graph that never contained them:

1. Find the RWF commits to hide from each commit's subject.
2. For each visible commit, replace each hidden parent with that parent's
   nearest visible ancestors.
3. Write a replacement commit for each visible commit whose parents changed,
   identical but for its `parent` lines, under a private namespace
   `refs/rwf-log/`, in one batch (`git cat-file --batch`,
   `git hash-object -w --stdin-paths`, `git update-ref --stdin`).
4. Run `git log --graph` with `GIT_REPLACE_REF_BASE=refs/rwf-log/`, starting
   from every branch and tag, each moved to its nearest visible commit.
5. Delete the `refs/rwf-log/` refs.

The real history is never changed: only that one `git log` process reads the
replacements (Git's normal namespace is `refs/replace/`), and the replacement
objects become unreachable and are removed by `git gc`.

By default every RWF commit is hidden. `--show` keeps chosen kinds visible
and hides the rest; `--hide` hides only chosen kinds. A selector is `KEY`,
`KEY:SUBKIND` or `all`:

| Key | Sub-kinds, from the subject |
| --- | --- |
| `VERSION` | `umbrella-align`, `issue-next`, `umbrella-next` |
| `EVIDENCE` | `FAIL`, `SKIP-FAIL`, `SKIP-SUCCEED`, `INCOMPLETE`; `SUCCEED` when the subject has no outcome word |
| `TICKETS` | `start`, `reopen`, `resume`, `reclaim`, `pause`, `abort`, `done`, `add` |
| `BRANCH`, `WORKAROUND`, `REFORMAT` | none |

**Script** (`C:/tmp/done-example-test/rwf-log2.pl`):

```perl
#!/usr/bin/perl
# Prototype of `rwf log`, approach 2: Git draws the filtered history itself.
#
# Usage: perl rwf-log2.pl [--show <sel>[,<sel>...] | --hide <sel>[,<sel>...]]
#                         [<git log options>...]
#   e.g. perl rwf-log2.pl
#        perl rwf-log2.pl --format='%h %s%d'
#        perl rwf-log2.pl --show EVIDENCE:FAIL,EVIDENCE:INCOMPLETE
#        perl rwf-log2.pl --hide TICKETS,VERSION:issue-next
#
# By default every RWF commit is hidden. A selector is KEY or KEY:SUBKIND,
# case-insensitive, or `all`:
#   --show <sel>...  keep the matching RWF commits visible, hide the rest;
#   --hide <sel>...  hide only the matching RWF commits.
# KEY is the word after RWF- (BRANCH, VERSION, EVIDENCE, TICKETS, WORKAROUND,
# REFORMAT). SUBKIND, read from the subject:
#   VERSION   umbrella-align, issue-next, umbrella-next (the words before "(")
#   EVIDENCE  FAIL, SKIP-FAIL, SKIP-SUCCEED, INCOMPLETE, or SUCCEED when the
#             subject has no outcome word
#   TICKETS   start, reopen, resume, reclaim, pause, abort, done, add (the
#             first word inside the parentheses)
#   others    none
#
# Hidden commits are removed from the history Git sees, using temporary
# replacement commits ("grafts"):
#   1. Find the RWF commits to hide, from each commit's subject
#      (git rev-list --all --format='%H %s', matched in Perl).
#   2. For each visible commit, replace each hidden parent by that parent's
#      nearest visible ancestors.
#   3. Write a replacement for every visible commit whose parents changed, in
#      a private namespace (refs/rwf-log/), in one batch: read the originals
#      with `git cat-file --batch`, rewrite their parent lines, write them with
#      `git hash-object -w --stdin-paths`, and create the refs with
#      `git update-ref --stdin`.
#   4. Run `git log --graph` with GIT_REPLACE_REF_BASE=refs/rwf-log/, starting
#      from every branch and tag, each moved to its nearest visible commit.
#   5. Delete the refs/rwf-log/ refs. The replacement objects are left for
#      `git gc` to remove.
# Git lays out and colours a graph that never contains the hidden commits, so
# every edge is drawn as Git would draw it, in any format.
use strict;
use warnings;
use File::Temp qw(tempdir);
use IPC::Open2;

my $BASE = 'refs/rwf-log/';

sub git_lines { my @l = `$_[0]`; chomp @l; return @l }

# --show / --hide (both "--show X" and "--show=X")
my ($mode, @sel) = ('hide-all');
my @git_args;
for (my $i = 0; $i < @ARGV; $i++) {
  if ($ARGV[$i] =~ /^--(show|hide)(?:=(.*))?$/) {
    die "rwf log: use --show or --hide, not both\n" if $mode ne 'hide-all' && $mode ne $1;
    $mode = $1;
    push @sel, split /,/, defined $2 ? $2 : $ARGV[++$i] // die "rwf log: --$1 needs a value\n";
  } else {
    push @git_args, $ARGV[$i];
  }
}
@ARGV = @git_args;

# KEY and SUBKIND of an RWF subject, or () for any other commit.
sub kind {
  my ($s) = @_;
  my ($key, $rest) = $s =~ /^RWF-([A-Z]+):\s*(.*)$/ or return ();
  my $sub = '';
  if ($key eq 'VERSION') { ($sub = $rest) =~ s/\s*\(.*//; $sub =~ s/\s+/-/g }
  elsif ($key eq 'EVIDENCE') { $sub = $rest =~ /^\S+\s+(\S+)/ ? $1 : 'SUCCEED' }
  elsif ($key eq 'TICKETS') { $sub = $1 if $rest =~ /\((\S+?)[\s)]/ }
  return ($key, $sub);
}
sub matches {
  my ($key, $sub) = @_;
  for (@sel) {
    return 1 if lc eq 'all';
    my ($k, $s) = split /:/, $_, 2;
    next unless uc $k eq $key;
    return 1 if !defined $s || lc $s eq lc $sub;
  }
  return 0;
}

# 1. hidden commits
my %hidden;
{
  for (git_lines(q{git rev-list --all "--format=%H %s"})) {
    next if /^commit /;    # rev-list prints a "commit <sha>" header line
    my ($c, $s) = split ' ', $_, 2;
    my ($key, $sub) = kind($s // '') or next;
    my $hide = $mode eq 'hide-all' ? 1
             : $mode eq 'show'     ? !matches($key, $sub)
             :                       matches($key, $sub);
    $hidden{$c} = 1 if $hide;
  }
}

# all commits with their parents
my %parents;
for (git_lines('git rev-list --all --parents')) {
  my ($c, @p) = split ' ';
  $parents{$c} = \@p;
}

# 2. nearest visible ancestors of a commit (itself if visible)
my %vis;
sub visible {
  my ($c) = @_;
  return [$c] unless $hidden{$c};
  return $vis{$c} if $vis{$c};
  my (%seen, @r);
  # iterative to avoid deep recursion on long hidden chains
  my @stack = @{ $parents{$c} || [] };
  my %done;
  while (@stack) {
    my $p = shift @stack;
    next if $done{$p}++;
    if (!$hidden{$p}) { push @r, $p unless $seen{$p}++ }
    elsif ($vis{$p}) { $seen{$_}++ or push @r, $_ for @{ $vis{$p} } }
    else { push @stack, @{ $parents{$p} || [] } }
  }
  return $vis{$c} = \@r;
}

my %graft;    # visible commit -> new parent list
for my $c (keys %parents) {
  next if $hidden{$c};
  my (%seen, @np);
  for my $p (@{ $parents{$c} }) { $seen{$_}++ or push @np, $_ for @{ visible($p) } }
  $graft{$c} = \@np if "@np" ne "@{ $parents{$c} }";
}

# 3. write the replacement commits in one batch
# inside the Git directory, by a relative path, so Perl and Git agree on it
# whatever their path conventions (e.g. MSYS Perl with Git for Windows)
chomp(my $gitdir = `git rev-parse --git-dir`);
my $tmp = tempdir('rwf-log-XXXXXX', DIR => $gitdir, CLEANUP => 1);
my @todo = sort keys %graft;
if (@todo) {
  my $pid = open2(my $out, my $in, 'git', 'cat-file', '--batch');
  binmode $out; binmode $in;
  my @paths;
  for my $i (0 .. $#todo) {
    print $in "$todo[$i]\n"; $in->flush;
    my $hdr = <$out>;
    my ($sha, $type, $size) = split ' ', $hdr;
    my $body;
    read $out, $body, $size; <$out>;    # content, then its newline
    my ($head, $rest) = split /\n\n/, $body, 2;
    my @h = grep { !/^parent / } split /\n/, $head;
    my $tree = shift @h;
    $head = join "\n", $tree, (map { "parent $_" } @{ $graft{$todo[$i]} }), @h;
    my $path = "$tmp/$i";
    open my $f, '>:raw', $path or die $!;
    print $f defined $rest ? "$head\n\n$rest" : "$head\n";
    close $f;
    push @paths, $path;
  }
  close $in; waitpid $pid, 0;
  my $pid2 = open2(my $o2, my $i2, 'git', 'hash-object', '-t', 'commit', '-w', '--stdin-paths');
  print $i2 "$_\n" for @paths; close $i2;
  my @new = <$o2>; chomp @new; waitpid $pid2, 0;
  open my $ur, '|-', 'git', 'update-ref', '--stdin' or die $!;
  print $ur "update $BASE$todo[$_] $new[$_]\n" for 0 .. $#todo;
  close $ur or die "update-ref failed";
}

# 4. start points: every branch and tag, moved to its nearest visible commit
my %start;
for (git_lines(q{git for-each-ref "--format=%(objectname) %(*objectname)" refs/heads refs/tags refs/remotes})) {
  my ($o, $peeled) = split ' ';
  my $c = $peeled || $o;
  next unless $parents{$c};
  $start{$_}++ for @{ visible($c) };
}

# Git only colours and decorates automatically when its own output is a
# terminal. Run from this wrapper, it can't tell (e.g. Git for Windows under
# mintty sees a pipe), so make the decision here, the way Git would: colour
# and decorations when our output is a terminal and TERM isn't dumb or unset.
# An explicit --color / --no-color / --decorate / --no-decorate wins.
my $tty = -t STDOUT && defined $ENV{TERM} && $ENV{TERM} ne 'dumb';
my @auto;
push @auto, '--color=always' if $tty && !grep { /^--(no-)?colou?r(=|$)/ } @ARGV;
push @auto, '--decorate'     if -t STDOUT && !grep { /^--(no-)?decorate(=|$)/ } @ARGV;

$ENV{GIT_REPLACE_REF_BASE} = $BASE;
system('git', 'log', '--graph', "--decorate-refs-exclude=$BASE*", @auto, @ARGV, sort keys %start);

# 5. clean up the private refs
open my $del, '|-', 'git', 'update-ref', '--stdin' or die $!;
print $del "delete $BASE$_\n" for @todo;
close $del;
```

**Results.** `perl rwf-log2.pl --color=never --format='%h %s%d'`, the part
around ticket 9's PRELIMs:

```text
| | | * 8331f9c Merge branch 'PRELIM-issue.9.0.2.1' into PRELIM-issue.9.0.4.0
| | |/|
| | | * dfb31ea p2.4 fix
| | | *   4f51f88 Merge branch 'PRELIM-issue.9.0.2.0' into PRELIM-issue.9.0.2.1
| | | |\
| | | | * aedb5e2 p1.3 fix
| | | | *   cab5321 Merge branch 'issue.9.0--ticket-9' into PRELIM-issue.9.0.2.0
| | | | |\
| | | | | * bb46542 i4
| | | | | * e7a3ce6 i2
| | | | | * cf7cd96 i1
| |_|_|_|/
|/| | | |
| | * | |   29d48c3 Merge branch 'PRELIM-issue.8.0.-1.0' into issue.5.0--umbrella-5 (tag: v4.0.0-issue.5.0.2.0)
```

`i1`'s parent was ticket 9's hidden identity commit, and every commit below it
on umbrella 5 is an RWF commit too, so its edge now runs to its nearest
visible ancestor, `main`'s first commit.

The same with `--show EVIDENCE:FAIL` keeps the three failed runs, connected
like any other commit:

```text
| | | | * aedb5e2 p1.3 fix
| | | | * 2696549 RWF-EVIDENCE: issue.9.0.2.1 FAIL (tag: v4.0.0-issue.9.0.2.1-CI-FAIL)
| | | | *   cab5321 Merge branch 'issue.9.0--ticket-9' into PRELIM-issue.9.0.2.0
| | | | |\
| | | | | * bb46542 i4
| | | | | * e4783db RWF-EVIDENCE: issue.9.0.1.0 FAIL (tag: v4.0.0-issue.9.0.1.0-CI-FAIL)
| | | | | * e7a3ce6 i2
| | | | | * f96452b RWF-EVIDENCE: issue.9.0.0.0 FAIL (tag: v4.0.0-issue.9.0.0.0-CI-FAIL)
| | | | | * cf7cd96 i1
```

RWF commits left visible by each selector:

| Selector | Visible RWF commits |
| --- | --- |
| (none) | none |
| `--show EVIDENCE:FAIL,EVIDENCE:INCOMPLETE` | 3 `FAIL`, 3 `INCOMPLETE` |
| `--show TICKETS:start` | the 6 starts |
| `--hide TICKETS,VERSION:issue-next` | all `BRANCH` and `EVIDENCE`, `umbrella-align` and `umbrella-next` |
| `--show all` | all 57: 7 `BRANCH`, 13 `EVIDENCE`, 14 `TICKETS`, 23 `VERSION` |

No `refs/rwf-log/` refs or temporary directory remain after a run.

**Conclusion:** grafting around the hidden commits lets Git draw the filtered
history itself: the graph stays connected and Git's colouring is correct by
construction, in any `--format` including Git's default (with its `Merge:`
lines), and chosen RWF commits can be kept visible. Open points:

- A branch or tag whose tip is a hidden commit loses its label, since Git no
  longer shows that commit (here `issue.1.0--buffer`,
  `issue.5.0--umbrella-5` and `issue.9.0--ticket-9`, which end in
  `RWF-VERSION` commits). Temporary refs at each one's nearest visible commit
  could restore the label.
- Run from a wrapper, Git can't tell its output is a terminal (Git for
  Windows under mintty sees a pipe), so the wrapper chooses colour and
  decorations itself; that choice has not yet been tried in a terminal.
- The time to write the replacements on a large history has not been
  measured.

## Ticket Records: Storage in the Code vs on `rwf/UMBRELLA-main`

**Checks:** whether keeping the ticket records in the code (`tickets.csv` on
the code branches, under a permanent buffer umbrella) or only on the orphan
branch `rwf/UMBRELLA-main` makes a difference to speed, to behaviour under
concurrent workers, to a contested or offline `start`, or to repository
growth.

**Nutshell rule:** none yet. Both are candidate designs for where ticket
records live; the choice is open.

**Ran:** locally, Git 2.49.0.windows.1 and Python 3.13.1, on 2026-11-30
between 17:05 and 18:20 UTC. Each variant has a bare repository as the
server and one clone per worker.

The model:

- **In code:** tickets live under a buffer umbrella (`issue.1.0--buffer`).
  `start` is an `RWF-TICKETS` commit on the parent, pushed, then the issue
  branch is made from it; `done` is an `RWF-TICKETS` commit on the PRELIM,
  which lands with the merge.
- **On `rwf/UMBRELLA-main`:** tickets live under `main`. `start` and `done`
  are `RWF-TICKETS` commits on `rwf/UMBRELLA-main`; a landing pushes `main` and
  `rwf/UMBRELLA-main` in one atomic push.
- **Both:** a rejected push is followed by a fetch and a merge of the server's
  copy, with the `tickets.csv` merge driver reconciling the records (an
  ownership conflict fails the operation), and the push is retried. Tests and
  version commits are left out, since they cost the same in both.

**Merge-driver wrapper** (`C:/tmp/storage-bench/driver.sh`), counting each run
before calling the stand-in driver `C:/tmp/done-example-test/tickets-merge.sh`,
which implements the table under
[Ordering and Merging](Workflow_in_a_Nutshell.md#ordering-and-merging):

```sh
#!/bin/sh
# Merge driver wrapper for the storage benchmark: counts each run in <log>,
# then runs the tickets.csv stand-in driver.
# Usage (from Git): driver.sh <log> %O %A %B %P
log=$1; shift
echo run >> "$log"
exec sh /c/tmp/done-example-test/tickets-merge.sh "$@"
```

**Script** (`C:/tmp/storage-bench/bench.py`):

```python
"""Benchmark the two ticket-record storage variants against a bare "server".

  code    records in the code: tickets.csv on the code branches; tickets live
          under a permanent buffer umbrella (issue.1.0--buffer); `start` is a
          RWF-TICKETS commit on the parent (the buffer), pushed; `done` is a
          RWF-TICKETS commit on the PRELIM, landed with the merge.
  orphan  records only on the orphan branch rwf/UMBRELLA-main; tickets live
          directly under main; `start` and `done` are RWF-TICKETS commits on
          rwf/UMBRELLA-main; a landing pushes main and rwf/UMBRELLA-main in one
          atomic push.

Both variants: a rejected push is followed by a fetch and a merge of the
server's copy (the tickets.csv merge driver reconciles the records; an
ownership conflict fails the operation), then the push is retried. Tests and
version commits are left out: they cost the same in both variants.

Scenarios (each run for both variants):
  single      one worker, 10 tickets in turn: time of start, a code commit and
              done, with the local part and the push timed separately
  concurrent  2, 4 and 8 workers at once, 5 tickets each: wall time, push
              rejections, merges, merge-driver runs
  contested   8 workers start the same ticket at once: how many succeed
  offline     a start made offline, synchronised later: (a) when nobody else
              touched the ticket, (b) when someone else started it meanwhile
  growth      one worker, 300 tickets in turn; then repository size and the
              time of git log and of reading tickets.csv

Usage: python bench.py [scenario ...]   (default: all; growth takes longest)
"""
import csv
import io
import json
import os
import shutil
import stat
import subprocess
import sys
import threading
import time
from pathlib import Path

ROOT = Path(__file__).resolve().parent
WORK = ROOT / "work"
DRIVER = (ROOT / "driver.sh").as_posix()
HEADER = ["issue", "alias", "title", "dependencies", "state", "claim-history",
          "bump-ver", "revision"]
TICKETS = ".rwf/tickets/0-999.csv"
N_TICKETS = 400


class Rejected(Exception):
  """A push was rejected because the server moved."""


class Claimed(Exception):
  """The ticket is already claimed by someone else."""


def git(repo, *args, check=True, inp=None):
  """Run git in repo; return stdout."""
  r = subprocess.run(["git", "-C", str(repo), *args], capture_output=True,
                     text=True, input=inp)
  if check and r.returncode:
    raise subprocess.CalledProcessError(r.returncode, args, r.stdout, r.stderr)
  return r.stdout


# ---- tickets.csv ------------------------------------------------------------
def read_rows(path):
  with open(path, newline="", encoding="utf-8") as f:
    return list(csv.reader(f))


def write_rows(path, rows):
  buf = io.StringIO()
  csv.writer(buf, lineterminator="\n").writerows(rows)
  Path(path).write_text(buf.getvalue(), encoding="utf-8", newline="\n")


def tk_start(path, tid, who):
  rows = read_rows(path)
  for r in rows[1:]:
    if r[0] == str(tid):
      if r[4] != "not_started":
        raise Claimed(f"ticket {tid} is {r[4]} ({r[5].split('|')[0]})")
      r[4] = "active"
      r[5] = f"{who}|start~{time.time():.3f}|" + r[5]
      r[7] = str(int(r[7]) + 1)
  write_rows(path, rows)


def tk_done(path, tid):
  rows = read_rows(path)
  for r in rows[1:]:
    if r[0] == str(tid):
      i = r[5].index("|")
      j = r[5].index("|", i + 1)
      r[5] = r[5][:j + 1] + f"done~{time.time():.3f}~v0|" + r[5][j + 1:]
      r[4] = "completed"
      r[7] = str(int(r[7]) + 1)
  write_rows(path, rows)


def initial_rows():
  rows = [HEADER, ["1", "", "buffer", "", "active", "owner|start~0|", "minor", "1"]]
  rows += [[str(t), "", f"ticket-{t}", "", "not_started", "", "", "0"]
           for t in range(2, N_TICKETS + 2)]
  return rows


# ---- setup ------------------------------------------------------------------
def setup(variant, name):
  """Create the server and a seed history; return the server path."""
  base = WORK / f"{variant}-{name}"
  if base.exists():
    # Git's object files are read-only on Windows; make them writable first
    def unlock(func, path, _):
      os.chmod(path, stat.S_IWRITE)
      func(path)
    shutil.rmtree(base, onexc=unlock)
  base.mkdir(parents=True)
  server = base / "server.git"
  subprocess.run(["git", "init", "-q", "--bare", "-b", "main", str(server)], check=True)
  seed = base / "seed"
  subprocess.run(["git", "clone", "-q", str(server), str(seed)], check=True,
                 capture_output=True)
  configure(seed, base / "driver-seed.log")
  (seed / ".rwf").mkdir()
  (seed / ".rwf" / "version.txt").write_text("4.0.0\n")
  (seed / ".gitattributes").write_text("/.rwf/tickets/*.csv merge=rwf-tickets\n")
  git(seed, "add", "-A")
  git(seed, "commit", "-q", "-m", "main: initial")
  if variant == "code":
    git(seed, "checkout", "-q", "-b", "issue.1.0--buffer")
    git(seed, "commit", "-q", "--allow-empty", "-m",
        "RWF-BRANCH: issue.1.0 RWF-PARENT: main (4.0.0)")
    (seed / ".rwf" / "tickets").mkdir()
    write_rows(seed / TICKETS, initial_rows())
    git(seed, "add", "-A")
    git(seed, "commit", "-q", "-m", "RWF-TICKETS: issue.1.0.-1.0 (add)")
    git(seed, "push", "-q", "origin", "main", "issue.1.0--buffer")
  else:
    git(seed, "push", "-q", "origin", "main")
    git(seed, "checkout", "-q", "--orphan", "rwf/UMBRELLA-main")
    git(seed, "rm", "-q", "-r", "--cached", ".")
    for p in (".rwf", ".gitattributes"):
      shutil.rmtree(seed / p, ignore_errors=True) if (seed / p).is_dir() else (seed / p).unlink()
    (seed / ".rwf" / "tickets").mkdir(parents=True)
    (seed / ".gitattributes").write_text("/.rwf/tickets/*.csv merge=rwf-tickets\n")
    write_rows(seed / TICKETS, initial_rows())
    git(seed, "add", "-A")
    git(seed, "commit", "-q", "-m", "RWF-TICKETS: 4.0.0 (add)")
    git(seed, "push", "-q", "origin", "rwf/UMBRELLA-main")
  return base, server


def configure(repo, log):
  git(repo, "config", "user.name", "bench")
  git(repo, "config", "user.email", "bench@example.invalid")
  git(repo, "config", "merge.rwf-tickets.name", "RWF ticket records")
  git(repo, "config", "merge.rwf-tickets.driver",
      f"sh {DRIVER} {Path(log).as_posix()} %O %A %B %P")
  git(repo, "config", "gc.auto", "0")


# ---- a worker ---------------------------------------------------------------
class Worker:
  def __init__(self, variant, base, server, name):
    self.variant, self.name = variant, name
    self.repo = base / name
    self.log = base / f"driver-{name}.log"
    self.log.write_text("")
    subprocess.run(["git", "clone", "-q", str(server), str(self.repo)], check=True,
                   capture_output=True)
    configure(self.repo, self.log)
    self.parent = "issue.1.0--buffer" if variant == "code" else "main"
    if variant == "orphan":
      self.rec = base / f"{name}-records"
      git(self.repo, "worktree", "add", "-q", "-B", "rwf/UMBRELLA-main", str(self.rec),
          "origin/rwf/UMBRELLA-main")
    self.stats = {"rejected": 0, "merges": 0, "times": {}}
    self.offline = False

  def driver_runs(self):
    return len(self.log.read_text().split())

  def t(self, key, sec):
    self.stats["times"].setdefault(key, []).append(sec)

  def push(self, repo, *refs):
    if self.offline:
      return
    r = subprocess.run(["git", "-C", str(repo), "push", "-q", "--atomic", "origin", *refs],
                       capture_output=True, text=True)
    if r.returncode:
      self.stats["rejected"] += 1
      raise Rejected(r.stderr)

  def fetch(self):
    if not self.offline:
      git(self.repo, "fetch", "-q", "origin")

  def merge_server(self, repo, branch):
    """Merge the server's copy of branch into the local one (driver runs)."""
    self.stats["merges"] += 1
    r = subprocess.run(["git", "-C", str(repo), "merge", "-q", "--no-edit",
                        f"origin/{branch}"], capture_output=True, text=True)
    if r.returncode:
      git(repo, "merge", "--abort", check=False)
      raise Claimed(r.stderr.strip() or r.stdout.strip())

  # -- start: record the claim, then create the issue branch
  def start(self, tid):
    t0 = time.perf_counter()
    self.fetch()
    if self.variant == "code":
      rec, branch = self.repo, self.parent
      if not self.offline:
        git(rec, "checkout", "-q", "-B", branch, f"origin/{branch}")
      else:
        git(rec, "checkout", "-q", branch)
    else:
      rec, branch = self.rec, "rwf/UMBRELLA-main"
      if not self.offline:
        git(rec, "reset", "-q", "--hard", f"origin/{branch}")
    tk_start(rec / TICKETS, tid, self.name)
    git(rec, "commit", "-q", "-am", f"RWF-TICKETS: x ({'start'} issue.{tid}.0)")
    t1 = time.perf_counter()
    self.t("start-local", t1 - t0)
    self.sync(rec, branch)
    t2 = time.perf_counter()
    self.t("start-push", t2 - t1)
    base = branch if self.variant == "code" else ("main" if self.offline else "origin/main")
    git(self.repo, "checkout", "-q", "-B", f"issue.{tid}.0--t", base)
    git(self.repo, "commit", "-q", "--allow-empty", "-m",
        f"RWF-BRANCH: issue.{tid}.0 RWF-PARENT: x (v)")
    self.t("start-branch", time.perf_counter() - t2)

  def sync(self, rec, branch):
    """Push branch; on rejection fetch, merge the server's copy, retry.

    The merge has to happen on `branch` itself, so it is checked out for the
    merge (in the code variant the worker may be on its issue branch by then)
    and the previous checkout is restored afterwards.
    """
    head = git(rec, "symbolic-ref", "--short", "HEAD").strip()
    try:
      while True:
        try:
          self.push(rec, branch)
          return
        except Rejected:
          self.fetch()
          if head != branch:
            git(rec, "checkout", "-q", branch)
          self.merge_server(rec, branch)
    finally:
      if git(rec, "symbolic-ref", "--short", "HEAD").strip() != head:
        git(rec, "checkout", "-q", head)

  def code_commit(self, tid):
    t0 = time.perf_counter()
    f = self.repo / f"ticket-{tid}.txt"
    f.write_text(f"ticket {tid}\n")
    git(self.repo, "add", f.name)
    git(self.repo, "commit", "-q", "-m", f"ticket {tid} implementation")
    self.t("code-commit", time.perf_counter() - t0)

  # -- done: PRELIM, done record, landing merge, push
  def done(self, tid):
    t0 = time.perf_counter()
    issue = f"issue.{tid}.0--t"
    prelim = f"PRELIM-issue.{tid}.0"
    self.fetch()
    git(self.repo, "checkout", "-q", "-B", prelim, f"origin/{self.parent}")
    git(self.repo, "merge", "-q", "--no-ff", "--no-edit", issue)
    if self.variant == "code":
      tk_done(self.repo / TICKETS, tid)
      git(self.repo, "commit", "-q", "-am", f"RWF-TICKETS: issue.{tid}.0.0.0 (done)")
    else:
      git(self.rec, "reset", "-q", "--hard", "origin/rwf/UMBRELLA-main")
      tk_done(self.rec / TICKETS, tid)
      git(self.rec, "commit", "-q", "-am", f"RWF-TICKETS: issue.{tid}.0.0.0 (done)")
    self.land(prelim)
    t1 = time.perf_counter()
    self.t("done-local", t1 - t0)
    while True:
      try:
        if self.variant == "code":
          self.push(self.repo, self.parent)
        else:
          self.push(self.repo, self.parent, "rwf/UMBRELLA-main")
        break
      except Rejected:
        # reconstruct against the new tip: merge the server's parent into the
        # PRELIM (and the server's records), then land again
        self.fetch()
        git(self.repo, "checkout", "-q", prelim)
        self.merge_server(self.repo, self.parent)
        if self.variant == "orphan":
          self.merge_server(self.rec, "rwf/UMBRELLA-main")
        self.land(prelim)
    self.t("done-push", time.perf_counter() - t1)
    git(self.repo, "branch", "-q", "-D", prelim)

  def land(self, prelim):
    git(self.repo, "checkout", "-q", "-B", self.parent, f"origin/{self.parent}")
    git(self.repo, "merge", "-q", "--no-ff", "--no-edit", prelim)


def mean(xs):
  return sum(xs) / len(xs) if xs else 0.0


# ---- scenarios --------------------------------------------------------------
def single(variant):
  base, server = setup(variant, "single")
  w = Worker(variant, base, server, "w0")
  for tid in range(2, 12):
    w.start(tid); w.code_commit(tid); w.done(tid)
  return {k: round(mean(v) * 1000) for k, v in w.stats["times"].items()}


def concurrent(variant, n, k=5):
  base, server = setup(variant, f"conc{n}")
  ws = [Worker(variant, base, server, f"w{i}") for i in range(n)]
  errors = []

  def run(i, w):
    try:
      for j in range(k):
        tid = 2 + i * k + j
        w.start(tid); w.code_commit(tid); w.done(tid)
    except Exception as e:  # report, don't hide
      errors.append(f"{w.name}: {type(e).__name__}: {e}")

  t0 = time.perf_counter()
  th = [threading.Thread(target=run, args=(i, w)) for i, w in enumerate(ws)]
  for x in th: x.start()
  for x in th: x.join()
  wall = time.perf_counter() - t0
  done = verify_done(variant, server)
  return {"workers": n, "tickets": n * k, "completed": done,
          "wall_s": round(wall, 1), "per_ticket_s": round(wall / (n * k), 2),
          "rejected": sum(w.stats["rejected"] for w in ws),
          "merges": sum(w.stats["merges"] for w in ws),
          "driver_runs": sum(w.driver_runs() for w in ws),
          "errors": errors}


def verify_done(variant, server):
  ref = "issue.1.0--buffer" if variant == "code" else "rwf/UMBRELLA-main"
  text = git(server, "show", f"{ref}:{TICKETS}")
  return sum(1 for r in csv.reader(io.StringIO(text)) if len(r) > 4 and r[4] == "completed")


def contested(variant, n=8):
  base, server = setup(variant, "contest")
  ws = [Worker(variant, base, server, f"w{i}") for i in range(n)]
  ok, lost = [], []

  def run(w):
    try:
      w.start(2); ok.append(w.name)
    except Claimed as e:
      lost.append(w.name)
    except Exception as e:
      lost.append(f"{w.name} ({type(e).__name__})")

  th = [threading.Thread(target=run, args=(w,)) for w in ws]
  for x in th: x.start()
  for x in th: x.join()
  ref = "issue.1.0--buffer" if variant == "code" else "rwf/UMBRELLA-main"
  row = [r for r in csv.reader(io.StringIO(git(server, "show", f"{ref}:{TICKETS}")))
         if r[0] == "2"][0]
  return {"starters": n, "succeeded": len(ok), "refused": len(lost),
          "rejected_pushes": sum(w.stats["rejected"] for w in ws),
          "driver_runs": sum(w.driver_runs() for w in ws),
          "server_claimant": row[5].split("|")[0], "server_claims": row[5].count("start~")}


def offline(variant):
  base, server = setup(variant, "offline")
  a = Worker(variant, base, server, "a")
  b = Worker(variant, base, server, "b")
  out = {}
  # (a) a starts ticket 2 offline; nobody else touches it; b lands ticket 3
  a.offline = True
  a.start(2)
  b.start(3); b.code_commit(3); b.done(3)
  a.offline = False
  rec = a.repo if variant == "code" else a.rec
  branch = a.parent if variant == "code" else "rwf/UMBRELLA-main"
  try:
    a.sync(rec, branch)
    out["a_untouched"] = f"accepted after {a.stats['rejected']} rejection(s), " \
                         f"{a.driver_runs()} driver run(s)"
  except Claimed as e:
    out["a_untouched"] = f"refused: {e}"
  # (b) a starts ticket 4 offline; b starts ticket 4 online first
  r0, d0 = a.stats["rejected"], a.driver_runs()
  a.offline = True
  a.start(4)
  b.start(4)
  a.offline = False
  try:
    a.sync(rec, branch)
    out["a_conflict"] = "accepted (WRONG: two claimants)"
  except Claimed as e:
    out["a_conflict"] = f"refused after {a.stats['rejected'] - r0} rejection(s), " \
                        f"{a.driver_runs() - d0} driver run(s): {e}"
  return out


def growth(variant, n=300):
  base, server = setup(variant, "growth")
  w = Worker(variant, base, server, "w0")
  t0 = time.perf_counter()
  for tid in range(2, n + 2):
    w.start(tid); w.code_commit(tid); w.done(tid)
  total = time.perf_counter() - t0
  git(server, "gc", "-q")
  size = git(server, "count-objects", "-v")
  kib = sum(int(l.split()[1]) for l in size.splitlines()
            if l.split(":")[0] in ("size", "size-pack"))
  def timed(*a, reps=5):
    t = time.perf_counter()
    for _ in range(reps): git(server, *a)
    return round((time.perf_counter() - t) / reps * 1000)
  ref = "issue.1.0--buffer" if variant == "code" else "rwf/UMBRELLA-main"
  return {"tickets": n, "total_s": round(total), "per_ticket_s": round(total / n, 2),
          "server_kib_after_gc": kib,
          "commits_all": int(git(server, "rev-list", "--all", "--count")),
          "commits_main_side": int(git(server, "rev-list", "--count",
                                       "issue.1.0--buffer" if variant == "code" else "main")),
          "log_all_ms": timed("log", "--all", "--oneline"),
          "log_graph_all_ms": timed("log", "--all", "--graph", "--oneline"),
          "read_tickets_ms": timed("show", f"{ref}:{TICKETS}"),
          "records_history_ms": timed("log", "--oneline", ref, "--", TICKETS)}


def main():
  wanted = sys.argv[1:] or ["single", "concurrent", "contested", "offline", "growth"]
  results = {}
  for v in ("code", "orphan"):
    r = results[v] = {}
    if "single" in wanted: r["single_ms"] = single(v)
    if "concurrent" in wanted: r["concurrent"] = [concurrent(v, n) for n in (2, 4, 8)]
    if "contested" in wanted: r["contested"] = contested(v)
    if "offline" in wanted: r["offline"] = offline(v)
    if "growth" in wanted: r["growth"] = growth(v)
    print(json.dumps({v: r}, indent=1), flush=True)
  (ROOT / "results.json").write_text(json.dumps(results, indent=1))


if __name__ == "__main__":
  main()
```

### Results

**Single worker,** 10 tickets in turn, average in milliseconds:

| Step | In code | On `rwf/UMBRELLA-main` |
| --- | --- | --- |
| `start`: record the claim locally | 601 | 581 |
| `start`: push | 665 | 639 |
| `start`: create the issue branch | 242 | 246 |
| A code commit | 227 | 218 |
| `done`: PRELIM, record, landing merge | 1121 | 1189 |
| `done`: push | 594 | 597 |

**Concurrent workers,** 5 tickets each, all completed without errors:

| Workers | In code: wall time | Rejected pushes | Merges | Driver runs | On `rwf/UMBRELLA-main`: wall time | Rejected pushes | Merges | Driver runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2 (10 tickets) | 36.9 s | 11 | 11 | 11 | 37.6 s | 11 | 21 | 11 |
| 4 (20 tickets) | 81.1 s | 66 | 66 | 66 | 85.2 s | 69 | 132 | 69 |
| 8 (40 tickets) | 229.0 s | 314 | 314 | 314 | 241.4 s | 315 | 602 | 315 |

**Contested start,** 8 workers starting ticket 2 at the same moment, the same
in both: 1 succeeded and 7 were refused, each after one rejected push and one
merge-driver run reporting the ownership conflict; the server's record shows
one claimant and one claim.

**Offline start,** the same in both:

- A starts ticket 2 offline while B lands ticket 3: on reconnecting, A's push
  is rejected once, the merge driver reconciles the two rows, and the start is
  accepted.
- A starts ticket 4 offline while B starts ticket 4 online: on reconnecting,
  A's push is rejected and the merge driver reports
  `.rwf/tickets/0-999.csv: ticket 4: ownership conflict`; A's start is
  refused.

**Growth,** one worker, 300 tickets in turn:

| | In code | On `rwf/UMBRELLA-main` |
| --- | --- | --- |
| Total time | 1084 s (3.61 s per ticket) | 1055 s (3.52 s per ticket) |
| Server size after `git gc` | 677 KiB | 676 KiB |
| Commits | 1803, all on the code side | 1802: 1201 on the code side, 601 on `rwf/UMBRELLA-main` |
| `git log --all --oneline` | 89 ms | 66 ms |
| `git log --all --graph --oneline` | 91 ms | 67 ms |
| Read `tickets.csv` (`git show`) | 60 ms | 43 ms |
| History of `tickets.csv` | 85 ms | 61 ms |

**Conclusion:** performance does not decide between the two. A single worker
takes about 3.5 s per ticket in both, almost all of it Git process start-up on
Windows. Under concurrent workers both have the same rejected pushes and
merge-driver runs; the `rwf/UMBRELLA-main` variant is 2–5% slower because a
retried `done` merges both `main` and the records. Both degrade the same way
when many workers push at once, since every `start` and `done` goes through
one shared branch (the buffer, or `rwf/UMBRELLA-main`): with 8 workers the
total rate was lower than one worker's. The benchmark compresses a ticket's
life into seconds; with hours between `start` and `done`, and landings going
through the queue one at a time, collisions should be rare in real use.
Contested and offline starts behave correctly and identically. Repository
size is the same, and reads take under 0.1 s in both. The choice rests on
other grounds, such as familiarity and security.

## GitHub: Delayed Execution With an Environment Wait Timer

**Checks:** for the `GitHub` CI adapter's `ci delay` and `ci cancel`: whether
a workflow can be dispatched with inputs and held by an environment's wait
timer, and whether a run's own `GITHUB_TOKEN` can dispatch such a run and
cancel it while it waits.

**Nutshell rule:** [CI Adapter](Workflow_in_a_Nutshell.md#ci-adapter),
`ci delay` and `ci cancel` on the `GitHub` host, used by steps 2.1, 2.2 and
4.3 of [`kickstart`](Workflow_in_a_Nutshell.md#kickstart).

**Ran:** on `Ma-XX-oN/Disposable-001`, a public repository, on 2026-11-25
around 22:25 UTC.

**Environment**, created through the API (this is what `ci install` would do):

```sh
gh api -X PUT repos/Ma-XX-oN/Disposable-001/environments/rwf-delay -F wait_timer=1
```

It returned `"protection_rules":[{…,"type":"wait_timer","wait_timer":1}]`.

**Delayed workflow** (`.github/workflows/rwf-delayed.yml`):

```yaml
name: rwf-delayed

# Test of RWF's delayed execution: a dispatched run with inputs that waits out
# the rwf-delay environment's wait timer before running its job.
on:
  workflow_dispatch:
    inputs:
      parent:
        description: Parent key
        required: true
      prelim:
        description: PRELIM branch
        required: true

jobs:
  timed-out:
    runs-on: ubuntu-latest
    environment: rwf-delay
    steps:
      - name: Report
        run: |
          echo "Would run: rwf umbrella kickstart ${{ inputs.parent }} --timed-out ${{ inputs.prelim }}"
          date -u
```

**Dispatcher** (`.github/workflows/rwf-dispatcher.yml`), using only the run's
own `GITHUB_TOKEN`:

```yaml
name: rwf-dispatcher

# Test: can the workflow's own GITHUB_TOKEN dispatch rwf-delayed with inputs,
# and cancel one of those runs while it waits on the environment timer?
on:
  workflow_dispatch:

permissions:
  actions: write
  contents: read

jobs:
  dispatch:
    runs-on: ubuntu-latest
    env:
      GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      GH_REPO: ${{ github.repository }}
    steps:
      - name: Dispatch two delayed runs
        run: |
          date -u
          gh workflow run rwf-delayed.yml -f parent=issue.5.0 -f prelim=PRELIM-keep
          gh workflow run rwf-delayed.yml -f parent=issue.5.0 -f prelim=PRELIM-cancel
      - name: Cancel the second while it waits
        run: |
          sleep 20
          gh run list --workflow rwf-delayed.yml --limit 5 --json databaseId,status,displayTitle,createdAt
          id=$(gh run list --workflow rwf-delayed.yml --limit 1 --json databaseId --jq '.[0].databaseId')
          echo "Cancelling run $id"
          gh run cancel "$id"
          sleep 5
          gh run view "$id" --json status,conclusion
```

**Started with** `gh workflow run rwf-dispatcher.yml -R Ma-XX-oN/Disposable-001`.

**Results:**

| Run | Workflow | Outcome |
| --- | --- | --- |
| 45713073087 | `rwf-dispatcher` | `success`: dispatched both runs and cancelled the second |
| 45713087688 | `rwf-delayed`, `PRELIM-keep` | `success`: job created 22:25:22, started 22:26:25, completed 22:26:27; printed `Would run: rwf umbrella kickstart issue.5.0 --timed-out PRELIM-keep` |
| 45713092347 | `rwf-delayed`, `PRELIM-cancel` | Listed with status `waiting`; `gh run cancel` replied "Request to cancel workflow 45713092347 submitted."; final state `completed` / `cancelled`, never reaching its job |

**Conclusion:**

- A run's own `GITHUB_TOKEN` can dispatch a `workflow_dispatch` run with
  inputs, and, with `actions: write`, cancel a run that is waiting on an
  environment.
- The wait timer delays the job, not the run: the run exists at once with
  status `waiting`, so `ci cancel` can find and cancel it.
- An environment with a wait timer can be created through the API.

GitHub documents that wait time does not consume billable minutes. Public
repositories are not billed at all, so this test could not confirm that.

## GitHub: Wait Timer on a Free Private Repository

**Checks:** whether a free private repository can have an environment wait
timer.

**Nutshell rule:** [Repository Adapter Scripts](Workflow_in_a_Nutshell.md#repository-adapter-scripts):
the `GitHub` host is only for public repositories and private ones on
Enterprise.

**Ran:** on `Ma-XX-oN/Disposable-000`, a private repository on GitHub Free, on
2026-11-26 around 03:31 UTC.

**Command:**

```sh
gh api -X PUT repos/Ma-XX-oN/Disposable-000/environments/rwf-delay -F wait_timer=1
```

**Result:**

```text
{"message":"Failed to create the environment protection rule. Please ensure the billing plan supports the wait timer protection rule.","documentation_url":"https://docs.github.com/rest/deployments/environments#create-or-update-an-environment","status":"422"}
```

**Conclusion:** GitHub refuses the wait timer with HTTP 422; it does not
silently ignore it. `ci install` on the `GitHub` host can report this error and
point to `GitHub_privateReg`.

## GitHub: Billing of a Sleeping Job

**Checks:** whether a job that only sleeps uses a private repository's Actions
minutes, which decides whether delayed execution can simply sleep.

**Nutshell rule:** none directly; it rules out a sleeping job as the delay
mechanism for private repositories.

**Ran:** on `Ma-XX-oN/Disposable-000`, private, on 2026-11-26 at 03:32 UTC.

**Workflow** (`.github/workflows/rwf-sleep-billing.yml`):

```yaml
name: rwf-sleep-billing

# Test: does a job that only sleeps count against the private repo's minutes?
on:
  workflow_dispatch:

jobs:
  sleep:
    runs-on: ubuntu-latest
    steps:
      - name: Sleep 60 seconds
        run: |
          date -u
          sleep 60
          date -u
```

**Started with** `gh workflow run rwf-sleep-billing.yml -R Ma-XX-oN/Disposable-000`
(run 45749528448). The job started at 03:32:09 and completed at 03:33:11 UTC.

**Results:**

- The run-timing endpoint (`gh api repos/Ma-XX-oN/Disposable-000/actions/runs/45749528448/timing`)
  reported `"total_ms":0` billable. Its documentation says "This endpoint is in
  the process of closing down", so its figures can't be trusted.
- The billing usage report
  (`gh api "/users/Ma-XX-oN/settings/billing/usage?year=2026&month=11&day=26"`)
  showed the real charge:

  ```text
  {"date":"2026-11-26T03:33:11Z","grossAmount":0.012,"quantity":2,"repositoryName":"Disposable-000","sku":"Actions Linux","unitType":"Minutes"}
  ```

**Conclusion:** sleeping is billed, and each job is rounded up to whole minutes:
62 seconds cost 2 minutes. A delay implemented as a sleeping job would cost the
whole delay on a private repository.

## GitHub: One-Shot Scheduled Workflow Committed by CI

**Checks:** whether a CI run can commit a one-shot scheduled workflow to `main`
with its own `GITHUB_TOKEN`. GitHub only runs scheduled workflows from the
default branch, and a workflow's cron expression is fixed in its file.

**Nutshell rule:** this was the proposed `GitHub_privateReg` delayed execution
(see [Superseded Design](#superseded-design-one-shot-delayed-execution-on-main)).

**Ran:** on `Ma-XX-oN/Disposable-001`, public, on 2026-11-26 at 03:41 UTC
(run 45750483868). The test was not repeated on the private repository, since
the token's permissions are the same there.

**Workflow** (`.github/workflows/rwf-oneshot-setup.yml`):

```yaml
name: rwf-oneshot-setup

# Test of RWF's GitHub_privateReg delayed execution: commit a one-shot
# scheduled workflow to main (as the CI's own GITHUB_TOKEN), which fires once
# at the deadline and then deletes itself.
on:
  workflow_dispatch:
    inputs:
      delay_minutes:
        description: Minutes until the one-shot fires
        default: '12'

permissions:
  contents: write

jobs:
  setup:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Commit a one-shot scheduled workflow
        run: |
          read M H D Mo <<< "$(date -u -d "+${{ inputs.delay_minutes }} minutes" '+%M %H %d %m')"
          id=$(date -u '+%Y%m%d%H%M%S')
          f=.github/workflows/rwf-oneshot-$id.yml
          cat > "$f" <<EOF
          name: rwf-oneshot-$id
          on:
            schedule:
              - cron: '$((10#$M)) $((10#$H)) $((10#$D)) $((10#$Mo)) *'
          permissions:
            contents: write
          jobs:
            fire:
              runs-on: ubuntu-latest
              steps:
                - uses: actions/checkout@v4
                - name: Fire and delete
                  run: |
                    date -u
                    echo "Would run: rwf umbrella kickstart issue.5.0 --timed-out PRELIM-oneshot"
                    git config user.name "github-actions[bot]"
                    git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
                    git rm -q "$f"
                    git commit -q -m "RWF-WORKAROUND: delayed execution"
                    git push -q
          EOF
          cat "$f"
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add "$f"
          git commit -q -m "RWF-WORKAROUND: delayed execution"
          git push -q
          echo "Scheduled for $H:$M UTC on $D/$Mo"
```

**Result:** the generated workflow was correct (`cron: '53 3 26 11 *'`), but
the push was refused:

```text
! [remote rejected] main -> main (refusing to allow a GitHub App to create or update workflow `.github/workflows/rwf-oneshot-20261126034111.yml` without `workflows` permission)
```

**Conclusion:** a run's own `GITHUB_TOKEN` can't create, change or delete
workflow files, and `workflows` is not a permission a workflow can request. A
one-shot scheduled workflow would need a stored credential with that scope:

- a personal access token can't be created through any GitHub API, only on the
  settings page;
- environment-scoped secrets, which would limit its use to `main`, aren't
  available in free private repositories.

The design was dropped. How free private repositories get delayed execution
is still to be decided.

## ChatGPT: Agent-Scheduled Manual-Test Timeout

**Checks:** delayed agent wake-up, successor task creation, self-disabling,
self-rescheduling, and isolation of two timers due at the same instant.

**Nutshell rule:** [CI Adapter](Workflow_in_a_Nutshell.md#ci-adapter):
`GitHub_privateReg` needs a manual-test timeout mechanism. Agent scheduling
is a candidate fallback, not an implemented `ci delay` or `ci cancel`
contract. The [Kickstart](Workflow_in_a_Nutshell.md#kickstart) deadline and
PRELIM identity remain authoritative.

**Ran:** ChatGPT web scheduled automations, November 25–26, 2026, Toronto
(EST, UTC−05:00); final registry readback November 27, 2026. No repository,
CI workflow or credentials were changed during testing. Scheduler version
was not exposed. Evidence is from scheduler run metadata and published
agent reports, not two independent providers.

### One-shot successor creation

A one-shot task requested a one-hour delay. Its stored target was
2026-11-26 00:35:41 EST, recorded start 00:35:18.940 (22.060 s early),
and completion 00:35:36.180. Task ID:
`6b07b6d7ee70819181c806b208eacaf8`; run ID:
`1261ddb5-7818-8322-b387-f9a828bf184f`.

The scheduled agent attempted to create a new one-shot successor with
a relative one-hour delay. The stored run report records this rejection:

```text
Automation creation is unavailable during an automation run.
```

The planned eight-sample chain stopped after one sample. The raw error
response was not separately retained. Do not depend on autonomous
creation of successor tasks.

### Controlled simultaneous-timer test

The initial self-modification experiment had an anomalously early
invocation. A subsequent staggered experiment did not isolate a
collision. Both were excluded from canonical timing acceptance;
the pending experimental timers were disabled. The controlled restart
preserved creation order (disable first, reschedule second), with
exactly two experimental tasks in the same conversation, due at the
same instant. Both used exact scheduling, timezone America/Toronto:

```text
BEGIN:VEVENT
DTSTART;TZID=America/Toronto:20261126T175000
RRULE:FREQ=HOURLY;COUNT=2
END:VEVENT
```

**Procedure:** create the tasks in an ordinary ChatGPT session. On waking,
each obtains the Toronto clock and reads its own and its peer's registry
records, including IDs, enabled states, schedules and run timestamps.

- Task One (`6b08a8e56abc81918ff06c5cb6bc8e01`): update only its own
  ID with `is_enabled=false`; reread both records and report changes.
- Task Two (`6b08a8eaf7b881918e4b5ed5f71ce7dd`): on the original first
  occurrence, update only its own ID with a nonrecurring VEVENT and
  relative DTSTART offset `{"hours":1}`, exact scheduling and Toronto
  timezone. Reread both records. On the replacement invocation, report
  timing and both records without any further update.

Neither task may modify its peer, create tasks or touch the repository.
The two-occurrence original schedule bounds the test if modification
fails. Accept starts within ±30 minutes of each recorded target.

**Results:** actual scheduler start minus scheduled time, not the
agent's first clock observation. All times November 26 EST.

| Invocation | Target | Start | Completion | Error (s) |
| --- | --- | --- | --- | ---: |
| One, disable | 17:50:00 | 17:54:04.833 | 17:54:29.408 | +244.833 |
| Two, reschedule | 17:50:00 | 17:54:19.373 | 17:54:38.359 | +259.373 |
| Two, replacement | 18:54:27 | 18:49:39.463 | 18:49:56.155 | −287.537 |

The first and replacement rows were reread directly from the registry
on November 27. The initial Task Two row is historical evidence from
the published run reports; the registry exposes only the latest run.
The reports record 10.035 s of overlapping execution lifetimes (not
parallel CPU execution), successful independent configuration updates
(`Automation updated.`, success=true), and no observed interference.
Task One disabled itself; Task Two replaced its recurrence with:

```text
BEGIN:VEVENT
DTSTART:20261126T235427Z
END:VEVENT
```

Final registry readback on November 27:

- Task One: disabled, next run null, last run
  `eb079835-02dc-832f-8ebf-1db9c6b5c0c7`, completed; no later run
  recorded after its original 18:50 recurrence.
- Task Two: disabled, next run null, replacement run
  `ea57b77a-796c-8323-951d-3d090e483ae2`, completed.

All three controlled invocations produced results within ±30 minutes.
Maximum absolute deviation: 287.537 s (4 min 47.537 s). Neither initial
invocation was missing or interrupted in the recorded results. Both
tasks are now inactive. The small sample does not guarantee future
reliability or exclude unexposed scheduler attempts.

**Conclusion:** self-disabling, self-rescheduling and overlapping
invocations worked in this controlled experiment. A pre-existing task
can change its own schedule without creating a successor task. For
RWF, agent-owned scheduling is a candidate for free private repositories
without consuming GitHub runner time while waiting. Keep the deadline
and PRELIM identity in authoritative RWF state; recheck both before
timeout dispatch, reject stale or duplicate operations and never expire
early. The replacement invocation was early, so an early wake must
preserve a future check (for example, reschedule for an appropriate later
time within tolerance). Hourly recurrence alone does not guarantee a
30-minute maximum delay. Authenticated GitHub dispatch from a scheduled
agent, actual RWF timeout processing, missed-wake recovery and repeated
self-rescheduling over many cycles remain untested. This is platform
feature evidence, not production adapter acceptance.

## GitHub: Tracker API Batching and Limits

**Checks:** how fast GitHub's API reads and writes tickets one at a time and in
batched GraphQL requests, and where its per-request and per-minute limits are.

**Nutshell rule:** the GitHub implementation of `.rwf/repo/tracker` (see
[Repository Adapter Scripts](Workflow_in_a_Nutshell.md#repository-adapter-scripts)),
whose rules are in [TRACKER_GITHUB.md](TRACKER_GITHUB.md): use batched GraphQL,
at most about 20 writes per request, at most about 70 created items per
minute, and resubmit items rejected as "submitted too quickly".

**Ran:** on 2026-11-19 with a personal `gh` login. The reads used
`Ma-XX-oN/RepoWorkflow`'s existing issues; the writes used
`Ma-XX-oN/Disposable-001`, where they created test issues from #5 onwards
(81 of them are still open).

### Reading 20 Ticket Descriptions

**Script** (`C:/tmp/desc-timing/timing.py`):

```python
"""Time fetching ticket descriptions from GitHub, per ticket and batched."""
import json
import random
import statistics
import subprocess
import sys
import time

REPO = "Ma-XX-oN/RepoWorkflow"
OWNER, NAME = REPO.split("/")
SAMPLE = 20


def run(args):
  """Run a command and return (seconds, stdout)."""
  start = time.perf_counter()
  out = subprocess.run(args, capture_output=True, text=True, check=True).stdout
  return time.perf_counter() - start, out


def all_issue_numbers():
  """Return every issue number (open and closed) in the repository."""
  _, out = run(["gh", "issue", "list", "--repo", REPO, "--state", "all",
                "--limit", "2000", "--json", "number"])
  return [i["number"] for i in json.loads(out)]


def time_individual(numbers):
  """Fetch each issue's body with its own request; return per-call seconds."""
  times = []
  for n in numbers:
    try:
      secs, out = run(["gh", "issue", "view", str(n), "--repo", REPO,
                       "--json", "body"])
      times.append(secs)
      print(f"  #{n}: {secs:.2f}s ({len(json.loads(out)['body'])} chars)")
    except Exception as exc:  # per-issue: keep timing the rest
      print(f"  #{n}: ERROR {exc}", file=sys.stderr)
  return times


def time_batched(numbers):
  """Fetch all bodies in one GraphQL request using aliases; return seconds."""
  fields = " ".join(f"i{n}: issue(number: {n}) {{ body }}" for n in numbers)
  query = f'query {{ repository(owner: "{OWNER}", name: "{NAME}") {{ {fields} }} }}'
  secs, _ = run(["gh", "api", "graphql", "-f", f"query={query}"])
  return secs


def main():
  """Sample random issues, then time individual and batched fetches."""
  numbers = all_issue_numbers()
  print(f"{len(numbers)} issues available")
  first = random.sample(numbers, SAMPLE)
  rest = [n for n in numbers if n not in first]
  second = random.sample(rest, SAMPLE)

  print(f"Individual fetches ({SAMPLE} random issues):")
  times = time_individual(first)
  print(f"  mean {statistics.mean(times):.2f}s, median {statistics.median(times):.2f}s, "
        f"min {min(times):.2f}s, max {max(times):.2f}s, total {sum(times):.2f}s")

  print(f"Batched GraphQL fetch ({SAMPLE} different random issues):")
  print(f"  total {time_batched(second):.2f}s")


if __name__ == "__main__":
  main()
```

**Result** (per-issue lines omitted):

```text
436 issues available
Individual fetches (20 random issues):
  mean 0.45s, median 0.44s, min 0.38s, max 0.60s, total 8.92s
Batched GraphQL fetch (20 different random issues):
  total 0.64s
```

### Creating 10 Tickets and Linking 9 Dependencies

**Script** (`C:/tmp/create-timing/create.py`):

```python
"""Time batched GitHub issue creation and dependency linking via GraphQL."""
import json
import subprocess
import sys
import time

REPO_ID = "R_kgDOVeap1g"  # Ma-XX-oN/Disposable-001
COUNT = 10
STAMP = time.strftime("%Y%m%d-%H%M%S")


def graphql(query):
  """Run a GraphQL query via gh; return (seconds, parsed JSON incl. errors)."""
  start = time.perf_counter()
  proc = subprocess.run(["gh", "api", "graphql", "-f", f"query={query}"],
                        capture_output=True, text=True)
  secs = time.perf_counter() - start
  try:
    data = json.loads(proc.stdout or "{}")
  except json.JSONDecodeError:
    data = {"raw": proc.stdout}
  if proc.returncode != 0:
    data.setdefault("stderr", proc.stderr.strip())
  return secs, data


def create_batch():
  """Create COUNT issues in one request; return (seconds, alias -> (id, number))."""
  letters = [chr(ord("A") + i) for i in range(COUNT)]
  fields = " ".join(
    f'{l}: createIssue(input: {{repositoryId: "{REPO_ID}", '
    f'title: "RWF batch-create test {STAMP} node {l}", '
    f'body: "Disposable test issue for RWF batched creation timing."}}) '
    f'{{ issue {{ id number }} }}'
    for l in letters)
  secs, data = graphql(f"mutation {{ {fields} }}")
  created = {}
  for l in letters:
    issue = ((data.get("data") or {}).get(l) or {}).get("issue")
    if issue:
      created[l] = (issue["id"], issue["number"])
  if data.get("errors") or data.get("stderr"):
    print("create errors:", json.dumps(data.get("errors") or data.get("stderr"))[:800])
  return secs, created


def link_batch(created):
  """Make B..J blocked by A in one request; return (seconds, response)."""
  a_id = created["A"][0]
  fields = " ".join(
    f'{l}: addBlockedBy(input: {{issueId: "{iid}", blockingIssueId: "{a_id}"}}) '
    f'{{ issue {{ number }} }}'
    for l, (iid, _) in created.items() if l != "A")
  return graphql(f"mutation {{ {fields} }}")


def main():
  """Create a batch of issues, then link dependencies, timing each step."""
  secs, created = create_batch()
  print(f"Created {len(created)}/{COUNT} issues in one request: {secs:.2f}s")
  print("  alias -> number:", {l: n for l, (_, n) in created.items()})
  if "A" in created and len(created) > 1:
    secs, data = link_batch(created)
    ok = sum(1 for v in (data.get("data") or {}).values() if v)
    print(f"Linked {ok}/{len(created) - 1} dependencies in one request: {secs:.2f}s")
    if data.get("errors") or data.get("stderr"):
      print("link errors:", json.dumps(data.get("errors") or data.get("stderr"))[:800])


if __name__ == "__main__":
  main()
```

**Result:**

```text
Created 10/10 issues in one request: 2.32s
  alias -> number: {'A': 5, 'B': 6, 'C': 7, 'D': 8, 'E': 9, 'F': 10, 'G': 11, 'H': 12, 'I': 13, 'J': 14}
Linked 9/9 dependencies in one request: 3.32s
```

### Creating 90 Tickets in One Request

**Script** (`C:/tmp/create-timing/create90.py`):

```python
"""Send one GraphQL request creating 90 issues; no retries. Report what happened."""
import json
import subprocess
import time

REPO_ID = "R_kgDOVeap1g"  # Ma-XX-oN/Disposable-001
COUNT = 90
STAMP = time.strftime("%Y%m%d-%H%M%S")


def main():
  """Create COUNT issues in a single request and summarise the response."""
  aliases = [f"n{i:02d}" for i in range(COUNT)]
  fields = " ".join(
    f'{a}: createIssue(input: {{repositoryId: "{REPO_ID}", '
    f'title: "RWF rate-limit test {STAMP} {a}", '
    f'body: "Disposable test issue for RWF secondary-rate-limit test."}}) '
    f'{{ issue {{ number }} }}'
    for a in aliases)
  start = time.perf_counter()
  proc = subprocess.run(
    ["gh", "api", "graphql", "-i", "-f", f"query=mutation {{ {fields} }}"],
    capture_output=True, text=True)
  secs = time.perf_counter() - start

  head, _, body = proc.stdout.partition("\r\n\r\n")
  status = head.splitlines()[0] if head else "(no status)"
  limit_headers = [l for l in head.splitlines()
                   if l.lower().startswith(("retry-after", "x-ratelimit"))]
  try:
    data = json.loads(body or "{}")
  except json.JSONDecodeError:
    data = {}

  created = [(a, v["issue"]["number"])
             for a, v in (data.get("data") or {}).items() if v and v.get("issue")]
  errors = data.get("errors") or []

  print(f"exit code {proc.returncode}, {secs:.2f}s, {status}")
  print("headers:", limit_headers)
  print(f"created {len(created)}/{COUNT}")
  if created:
    print(f"  first {created[0]}, last {created[-1]}")
  print(f"errors: {len(errors)}")
  for err in errors[:5]:
    print("  ", json.dumps(err)[:300])
  if proc.stderr.strip():
    print("stderr:", proc.stderr.strip()[:500])
  if not data:
    print("raw body:", body[:800])


if __name__ == "__main__":
  main()
```

**Result** (repeated stderr lines shortened):

```text
exit code 1, 8.28s, HTTP/2.0 200 OK
headers: ['X-Ratelimit-Limit: 5000', 'X-Ratelimit-Remaining: 4963', 'X-Ratelimit-Reset: 1795125308', 'X-Ratelimit-Resource: graphql', 'X-Ratelimit-Used: 37']
created 0/90
errors: 0
stderr: gh: Resource limits for this query exceeded.
Resource limits for this query exceeded.
…
```

The script reported 0 created because the response body was cut off, but 39
issues had in fact been created when GitHub stopped the request, as counted on
the repository afterwards.

### Creating 30 Tickets and Linking a Chain

**Script** (`C:/tmp/create-timing/create30.py`):

```python
"""Create 30 issues in one GraphQL request, then link them in a chain in one request."""
import json
import subprocess
import time

REPO_ID = "R_kgDOVeap1g"  # Ma-XX-oN/Disposable-001
COUNT = 30
STAMP = time.strftime("%Y%m%d-%H%M%S")


def graphql(query):
  """Run a GraphQL request; return (seconds, exit code, parsed body, stderr)."""
  start = time.perf_counter()
  proc = subprocess.run(["gh", "api", "graphql", "-f", f"query={query}"],
                        capture_output=True, text=True)
  secs = time.perf_counter() - start
  try:
    data = json.loads(proc.stdout) if proc.stdout.strip() else {}
  except json.JSONDecodeError:
    data = {"unparsed": proc.stdout[:500]}
  return secs, proc.returncode, data, proc.stderr.strip()


def report(label, secs, code, data, stderr, done, total):
  """Print a summary of one batch."""
  print(f"{label}: {done}/{total} succeeded, {secs:.2f}s, gh exit {code}")
  errors = data.get("errors") or []
  if errors:
    print(f"  {len(errors)} errors, first: {json.dumps(errors[0])[:300]}")
  if stderr:
    print("  stderr (first line):", stderr.splitlines()[0][:200])


def main():
  """Create COUNT issues, then make each blocked by its predecessor."""
  aliases = [f"n{i:02d}" for i in range(COUNT)]
  fields = " ".join(
    f'{a}: createIssue(input: {{repositoryId: "{REPO_ID}", '
    f'title: "RWF batch-30 test {STAMP} {a}", '
    f'body: "Disposable test issue for RWF batch-30 test."}}) '
    f'{{ issue {{ id number }} }}'
    for a in aliases)
  secs, code, data, stderr = graphql(f"mutation {{ {fields} }}")
  created = [(a, v["issue"]["id"], v["issue"]["number"])
             for a in aliases
             for v in [((data.get("data") or {}).get(a))] if v and v.get("issue")]
  report("Create", secs, code, data, stderr, len(created), COUNT)
  if created:
    print(f"  numbers #{created[0][2]}..#{created[-1][2]}")

  if len(created) < 2:
    return
  links = [(cur, prev) for prev, cur in zip(created, created[1:])]
  fields = " ".join(
    f'l{i:02d}: addBlockedBy(input: {{issueId: "{cur[1]}", blockingIssueId: "{prev[1]}"}}) '
    f'{{ issue {{ number }} }}'
    for i, (cur, prev) in enumerate(links))
  secs, code, data, stderr = graphql(f"mutation {{ {fields} }}")
  linked = sum(1 for v in (data.get("data") or {}).values() if v)
  report("Link", secs, code, data, stderr, linked, len(links))


if __name__ == "__main__":
  main()
```

**Result:**

```text
Create: 30/30 succeeded, 7.49s, gh exit 0
  numbers #54..#83
Link: 29/29 succeeded, 8.40s, gh exit 0
```

### Three Back-to-Back Batches of 30 Comments

**Script** (`C:/tmp/create-timing/comment90.py`), commenting on the 30 issues
from the previous test:

```python
"""Run 3 back-to-back batches of 30 addComment mutations; stop at the first error."""
import json
import subprocess
import time

OWNER, NAME = "Ma-XX-oN", "Disposable-001"
NUMBERS = list(range(54, 84))  # the 30 issues from the batch-30 test
BATCHES = 3
STAMP = time.strftime("%H%M%S")


def graphql(query, include_headers=False):
  """Run a GraphQL request; return (seconds, exit code, headers, body, stderr)."""
  args = ["gh", "api", "graphql", "-f", f"query={query}"]
  if include_headers:
    args.insert(3, "-i")
  start = time.perf_counter()
  proc = subprocess.run(args, capture_output=True, text=True)
  secs = time.perf_counter() - start
  out = proc.stdout.replace("\r\n", "\n")
  head, body = (out.split("\n\n", 1) + [""])[:2] if include_headers else ("", out)
  try:
    data = json.loads(body) if body.strip() else {}
  except json.JSONDecodeError:
    data = {"unparsed": body[:500]}
  return secs, proc.returncode, head, data, proc.stderr.strip()


def issue_ids():
  """Look up the GraphQL node IDs of the target issues."""
  fields = " ".join(f"i{n}: issue(number: {n}) {{ id }}" for n in NUMBERS)
  _, _, _, data, _ = graphql(
    f'query {{ repository(owner: "{OWNER}", name: "{NAME}") {{ {fields} }} }}')
  repo = data["data"]["repository"]
  return [repo[f"i{n}"]["id"] for n in NUMBERS]


def main():
  """Send the comment batches, reporting results and rate-limit headers."""
  ids = issue_ids()
  overall = time.perf_counter()
  for b in range(1, BATCHES + 1):
    fields = " ".join(
      f'c{i:02d}: addComment(input: {{subjectId: "{iid}", '
      f'body: "RWF rate-limit test {STAMP} batch {b} comment {i}"}}) '
      f'{{ commentEdge {{ node {{ id }} }} }}'
      for i, iid in enumerate(ids))
    secs, code, head, data, stderr = graphql(f"mutation {{ {fields} }}", True)
    done = sum(1 for v in (data.get("data") or {}).values() if v)
    status = head.splitlines()[0] if head else "(no status)"
    limits = [l for l in head.splitlines()
              if l.lower().startswith(("retry-after", "x-ratelimit-remaining",
                                       "x-ratelimit-used"))]
    errors = data.get("errors") or []
    print(f"Batch {b} at +{time.perf_counter() - overall:.1f}s: {done}/{len(ids)} "
          f"succeeded, {secs:.2f}s, gh exit {code}, {status}")
    print("  headers:", limits)
    if errors:
      print(f"  {len(errors)} errors, first: {json.dumps(errors[0])[:300]}")
    if stderr:
      print("  stderr (first line):", stderr.splitlines()[0][:200])
    if errors or code != 0 or done < len(ids):
      print("Stopping at first failure; no retries.")
      break


if __name__ == "__main__":
  main()
```

**Result:**

```text
Batch 1 at +8.8s: 30/30 succeeded, 8.77s, gh exit 0, HTTP/2.0 200 OK
  headers: ['X-Ratelimit-Remaining: 4956', 'X-Ratelimit-Used: 44']
Batch 2 at +17.7s: 30/30 succeeded, 8.96s, gh exit 0, HTTP/2.0 200 OK
  headers: ['X-Ratelimit-Remaining: 4955', 'X-Ratelimit-Used: 45']
Batch 3 at +24.2s: 20/30 succeeded, 6.41s, gh exit 1, HTTP/2.0 200 OK
  headers: ['X-Ratelimit-Remaining: 4954', 'X-Ratelimit-Used: 46']
  10 errors, first: {"type": "UNPROCESSABLE", "path": ["c20"], "locations": [{"line": 1, "column": 3022}], "message": "was submitted too quickly"}
  stderr (first line): gh: was submitted too quickly
Stopping at first failure; no retries.
```

### Conclusion

- Batching reads in one GraphQL request is about 14 times faster for 20
  tickets (0.64 s against 8.92 s), and reads need no pacing.
- GitHub processes the mutations in a request one after another, at roughly
  0.2–0.3 s each, so batching writes saves connection overhead but not GitHub's
  own processing time.
- A request is stopped after about 10 s: the 90-issue request was cut off at
  39 issues (~8.3 s), and 30 comments took 8.8–9.0 s.
- At most 80 items of created content are accepted per minute, counted per item
  rather than per request: exactly 80 comments succeeded within ~24 s, and the
  rest were rejected with "was submitted too quickly".
- Each request cost 1 point of the 5,000-per-hour budget, however many
  mutations it held.
- Rejections arrive as per-item errors inside an HTTP 200 response, and `gh`
  can exit non-zero while still returning the items that succeeded.

## GitHub: Content Limits for Changes and for CI

**Checks:** which account comments posted by CI appear under; which kinds of
change count toward the 80-per-minute content limit; how the limits apply to
CI's own `GITHUB_TOKEN`; and whether CI and a person share one allowance.

**Nutshell rule:** the GitHub tracker adapter's rules in
[TRACKER_GITHUB.md](TRACKER_GITHUB.md), and the
[Contact Adapter](Workflow_in_a_Nutshell.md#contact-adapter), which states the
full claimant in each comment because CI's comments carry no person's name.

**Ran:** on `Ma-XX-oN/Disposable-001`, public, on 2026-11-26, using the 30 test
issues #54–#83 from the [tracker tests](#creating-30-tickets-and-linking-a-chain),
each of #55–#83 blocked by its predecessor. Every change made was undone, so
the issues ended as they began.

### Which Account CI Comments Appear Under

**Workflow** (`.github/workflows/rwf-ci-comment.yml`):

```yaml
name: rwf-ci-comment

# Test: which account does a comment posted with the run's own GITHUB_TOKEN
# appear under, through both the REST CLI and GraphQL?
on:
  workflow_dispatch:

permissions:
  issues: write
  contents: read

jobs:
  comment:
    runs-on: ubuntu-latest
    env:
      GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      GH_REPO: ${{ github.repository }}
    steps:
      - name: Comment through gh issue comment
        run: |
          gh issue comment 54 --body "RWF CI comment author test (gh issue comment), run $GITHUB_RUN_ID"
      - name: Comment through GraphQL addComment
        run: |
          owner=${GITHUB_REPOSITORY%/*}
          name=${GITHUB_REPOSITORY#*/}
          id=$(gh api graphql -f query="query { repository(owner: \"$owner\", name: \"$name\") { issue(number: 54) { id } } }" --jq .data.repository.issue.id)
          gh api graphql -f query="mutation { addComment(input: {subjectId: \"$id\", body: \"RWF CI comment author test (GraphQL), run $GITHUB_RUN_ID\"}) { commentEdge { node { author { login } } } } }"
      - name: Report the rate-limit budget of this token
        run: |
          gh api rate_limit --jq '{core: .resources.core, graphql: .resources.graphql}'
```

A first version failed to load because one step was written as a one-line
`run:` containing `{core: …}`, which YAML read as a nested mapping; every `run`
above is a `|` block.

**Result** (run 45849899278): the GraphQL mutation returned
`"author":{"login":"github-actions"}`, the rate-limit report gave
`"core":{"limit":5000,…}` and `"graphql":{"limit":5000,…}`, and the two new
comments on #54 read:

```text
{"body":"RWF CI comment author test (gh issue comment), run 45849899278","type":"Bot","user":"github-actions[bot]"}
{"body":"RWF CI comment author test (GraphQL), run 45849899278","type":"Bot","user":"github-actions[bot]"}
```

### What Counts Toward the 80 a Minute

**Script** (`C:/tmp/mutation-count/test.py`), run on the personal login, first
for all three sets with batches of 20, then again for `close/reopen` with
batches of 10 (`test.py close/reopen 10`):

```python
"""Test which kinds of GitHub change count toward the 80-per-minute
content-creation limit.

For each kind of change: wait for a fresh minute, make 60 changes of that kind
(3 batched GraphQL requests of 20), then immediately post 30 comments in one
request. If the change counts, only about 20 comments succeed (60 + 20 = 80);
if it doesn't, all 30 do. Changes are undone by the second half of each set
(edits restore the body, closes are reopened, unlinks are relinked).
"""
import json
import subprocess
import sys
import time

sys.stdout.reconfigure(encoding="utf-8")

OWNER, NAME = "Ma-XX-oN", "Disposable-001"
NUMBERS = list(range(54, 84))  # 30 test issues; #55..#83 each blocked by its predecessor
BODY = "Disposable test issue for RWF batch-30 test."
WAIT = 70  # seconds, so each set starts in a fresh minute
BATCH = int(sys.argv[2]) if len(sys.argv) > 2 else 20  # changes per request
ONLY = sys.argv[1] if len(sys.argv) > 1 else None  # run only this set
STAMP = time.strftime("%H%M%S")


def graphql(query):
  """Run a GraphQL request; return (seconds, exit code, data, errors)."""
  start = time.perf_counter()
  proc = subprocess.run(["gh", "api", "graphql", "-f", f"query={query}"],
                        capture_output=True, text=True)
  secs = time.perf_counter() - start
  try:
    body = json.loads(proc.stdout) if proc.stdout.strip() else {}
  except json.JSONDecodeError:
    body = {}
  return secs, proc.returncode, body.get("data") or {}, body.get("errors") or []


def issue_ids():
  """Return {number: node id} for the test issues."""
  fields = " ".join(f"i{n}: issue(number: {n}) {{ id }}" for n in NUMBERS)
  _, _, data, _ = graphql(
    f'query {{ repository(owner: "{OWNER}", name: "{NAME}") {{ {fields} }} }}')
  return {n: data["repository"][f"i{n}"]["id"] for n in NUMBERS}


def run_batches(label, mutations):
  """Send mutations in batches of 20; report successes and first error."""
  done = 0
  for i in range(0, len(mutations), BATCH):
    chunk = mutations[i:i + BATCH]
    fields = " ".join(f"m{j:02d}: {m}" for j, m in enumerate(chunk))
    secs, code, data, errors = graphql(f"mutation {{ {fields} }}")
    ok = sum(1 for v in data.values() if v)
    done += ok
    first = errors[0]["message"] if errors else ""
    print(f"  {label} batch {i // BATCH + 1}: {ok}/{len(chunk)} ok, {secs:.2f}s"
          + (f", first error: {first}" if first else ""))
  return done


def comments(ids, label):
  """Post one comment on each test issue in a single request."""
  mutations = [f'addComment(input: {{subjectId: "{ids[n]}", '
               f'body: "RWF mutation-count test {STAMP} after {label}"}}) '
               f'{{ commentEdge {{ node {{ id }} }} }}' for n in NUMBERS]
  return run_batches("comments", mutations[:20]) + run_batches("comments", mutations[20:])


def main():
  """Run the three sets: edits, close/reopen, unlink/relink."""
  ids = issue_ids()
  sets = {
    "edits": [f'updateIssue(input: {{id: "{ids[n]}", body: "{BODY} (edited {STAMP})"}}) '
              f'{{ issue {{ number }} }}' for n in NUMBERS]
             + [f'updateIssue(input: {{id: "{ids[n]}", body: "{BODY}"}}) '
                f'{{ issue {{ number }} }}' for n in NUMBERS],
    "close/reopen": [f'closeIssue(input: {{issueId: "{ids[n]}"}}) {{ issue {{ number }} }}'
                     for n in NUMBERS]
                    + [f'reopenIssue(input: {{issueId: "{ids[n]}"}}) {{ issue {{ number }} }}'
                       for n in NUMBERS],
    "unlink/relink": [f'removeBlockedBy(input: {{issueId: "{ids[n]}", '
                      f'blockingIssueId: "{ids[n - 1]}"}}) {{ issue {{ number }} }}'
                      for n in NUMBERS[1:]]
                     + [f'addBlockedBy(input: {{issueId: "{ids[n]}", '
                        f'blockingIssueId: "{ids[n - 1]}"}}) {{ issue {{ number }} }}'
                        for n in NUMBERS[1:]],
  }
  for label, mutations in sets.items():
    if ONLY and label != ONLY:
      continue
    print(f"Waiting {WAIT}s for a fresh minute...")
    time.sleep(WAIT)
    start = time.perf_counter()
    print(f"{label}: {len(mutations)} changes")
    run_batches(label, mutations)
    posted = comments(ids, label)
    print(f"  => {posted}/30 comments posted, {time.perf_counter() - start:.1f}s after the set began")


if __name__ == "__main__":
  main()
```

**Result of the first run** (batches of 20; comment lines omitted):

```text
edits: 60 changes
  edits batch 1: 0/20 ok, 11.23s
  edits batch 2: 20/20 ok, 10.15s
  edits batch 3: 20/20 ok, 9.29s
  => 30/30 comments posted, 39.6s after the set began
close/reopen: 60 changes
  close/reopen batch 1: 0/20 ok, 10.72s
  close/reopen batch 2: 0/20 ok, 10.92s
  close/reopen batch 3: 0/20 ok, 10.69s
  => 30/30 comments posted, 40.6s after the set began
unlink/relink: 58 changes
  unlink/relink batch 1: 20/20 ok, 5.16s
  unlink/relink batch 2: 20/20 ok, 5.69s
  unlink/relink batch 3: 18/18 ok, 5.58s
  => 30/30 comments posted, 26.6s after the set began
```

The "0/20 ok" batches, at 10–11 s each, were cut off by GitHub's per-request
time limit, so their responses were lost even though changes were made. The
changes actually made were counted from the issues' own histories, as closed
and reopened events (`timelineItems`) and body edits (`userContentEdits`) since
the test began: 58 edits, 27 closes and 23 reopens. The cut-off left #61–#63
closed; they were reopened by hand.

**Result of the rerun** of `close/reopen` with batches of 10:

```text
close/reopen: 60 changes
  close/reopen batch 1: 10/10 ok, 6.99s
  close/reopen batch 2: 10/10 ok, 6.77s
  close/reopen batch 3: 10/10 ok, 6.83s
  close/reopen batch 4: 10/10 ok, 6.74s
  close/reopen batch 5: 10/10 ok, 6.35s
  close/reopen batch 6: 10/10 ok, 6.70s
  => 30/30 comments posted, 49.3s after the set began
```

### Content Limits for CI's Own Token

**Workflow** (`.github/workflows/rwf-ci-limits.yml`) and its script
(`.github/rwf-ci-limits.py`):

```yaml
name: rwf-ci-limits

# Test: how the content-creation limits behave for the run's own GITHUB_TOKEN.
on:
  workflow_dispatch:

permissions:
  issues: write
  contents: read

jobs:
  limits:
    runs-on: ubuntu-latest
    env:
      GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      GH_REPO: ${{ github.repository }}
    steps:
      - uses: actions/checkout@v4
      - name: Report the token's rate-limit budget
        run: |
          gh api rate_limit --jq '{core: .resources.core, graphql: .resources.graphql}'
      - name: Post three rounds of 30 comments
        run: |
          python3 .github/rwf-ci-limits.py
```

```python
"""Run 3 back-to-back rounds of 30 addComment mutations with the CI token,
in requests of 10, reporting successes and rate-limit headers; stop at the
first rejection. Mirrors the personal-login comment test."""
import json
import os
import subprocess
import time

OWNER, NAME = os.environ["GITHUB_REPOSITORY"].split("/")
NUMBERS = list(range(54, 84))
ROUNDS = 3
BATCH = 10
STAMP = time.strftime("%H%M%S")


def graphql(query, headers=False):
  """Run a GraphQL request; return (seconds, exit code, header lines, data, errors)."""
  args = ["gh", "api", "graphql", "-f", f"query={query}"]
  if headers:
    args.insert(3, "-i")
  start = time.perf_counter()
  proc = subprocess.run(args, capture_output=True, text=True)
  secs = time.perf_counter() - start
  out = proc.stdout.replace("\r\n", "\n")
  head, body = (out.split("\n\n", 1) + [""])[:2] if headers else ("", out)
  try:
    parsed = json.loads(body) if body.strip() else {}
  except json.JSONDecodeError:
    parsed = {}
  return secs, proc.returncode, head.splitlines(), parsed.get("data") or {}, parsed.get("errors") or []


def main():
  """Post the comment rounds and report each request."""
  fields = " ".join(f"i{n}: issue(number: {n}) {{ id }}" for n in NUMBERS)
  _, _, _, data, _ = graphql(
    f'query {{ repository(owner: "{OWNER}", name: "{NAME}") {{ {fields} }} }}')
  ids = [data["repository"][f"i{n}"]["id"] for n in NUMBERS]
  overall = time.perf_counter()
  total = 0
  for r in range(1, ROUNDS + 1):
    for i in range(0, len(ids), BATCH):
      chunk = ids[i:i + BATCH]
      fields = " ".join(
        f'c{j:02d}: addComment(input: {{subjectId: "{iid}", '
        f'body: "RWF CI limit test {STAMP} round {r} comment {i + j}"}}) '
        f'{{ commentEdge {{ node {{ id }} }} }}'
        for j, iid in enumerate(chunk))
      secs, code, head, data, errors = graphql(f"mutation {{ {fields} }}", True)
      ok = sum(1 for v in data.values() if v)
      total += ok
      limits = [l for l in head if l.lower().startswith(("x-ratelimit-limit", "x-ratelimit-remaining", "x-ratelimit-used"))]
      print(f"Round {r} request {i // BATCH + 1} at +{time.perf_counter() - overall:.1f}s: "
            f"{ok}/{len(chunk)} ok, {secs:.2f}s, exit {code}, total {total}")
      print("  ", limits)
      if errors:
        print(f"   {len(errors)} errors, first: {errors[0].get('message')}")
        print("Stopping at first rejection.")
        return


if __name__ == "__main__":
  main()
```

**Result** (run 45851653429; requests 2–7 omitted):

```text
{"core":{"limit":5000,"remaining":5000,"reset":1795711317,"used":0},"graphql":{"limit":5000,"remaining":4996,"reset":1795710677,"used":4}}
Round 1 request 1 at +3.2s: 10/10 ok, 3.21s, exit 0, total 10
   ['X-Ratelimit-Limit: 5000', 'X-Ratelimit-Remaining: 4995', 'X-Ratelimit-Used: 5']
…
Round 3 request 2 at +30.2s: 10/10 ok, 3.79s, exit 0, total 80
   ['X-Ratelimit-Limit: 5000', 'X-Ratelimit-Remaining: 4988', 'X-Ratelimit-Used: 12']
Round 3 request 3 at +31.1s: 0/10 ok, 0.92s, exit 1, total 80
   ['X-Ratelimit-Limit: 5000', 'X-Ratelimit-Remaining: 4987', 'X-Ratelimit-Used: 13']
   10 errors, first: was submitted too quickly
Stopping at first rejection.
```

### CI and a Person Posting at the Same Time

**Script** (`.github/rwf-overlap.py`), run by the workflow below and, at the
same moment, locally on the personal login:

```python
"""Post COUNT comments, in requests of 10, starting at a given UTC epoch time,
reporting successes; stop at the first rejection. Run at the same moment by
CI (its GITHUB_TOKEN) and locally (a personal login) to see whether the two
accounts share the 80-per-minute content limit.

Usage: rwf-overlap.py <owner/repo> <start-epoch> <count> <label>
"""
import json
import subprocess
import sys
import time

REPO, START, COUNT, LABEL = sys.argv[1], int(sys.argv[2]), int(sys.argv[3]), sys.argv[4]
OWNER, NAME = REPO.split("/")
NUMBERS = list(range(54, 84))
BATCH = 10


def graphql(query):
  """Run a GraphQL request; return (seconds, data, errors)."""
  start = time.perf_counter()
  proc = subprocess.run(["gh", "api", "graphql", "-f", f"query={query}"],
                        capture_output=True, text=True)
  secs = time.perf_counter() - start
  try:
    parsed = json.loads(proc.stdout) if proc.stdout.strip() else {}
  except json.JSONDecodeError:
    parsed = {}
  return secs, parsed.get("data") or {}, parsed.get("errors") or []


def main():
  """Wait for the start time, then post the comments."""
  fields = " ".join(f"i{n}: issue(number: {n}) {{ id }}" for n in NUMBERS)
  _, data, _ = graphql(f'query {{ repository(owner: "{OWNER}", name: "{NAME}") {{ {fields} }} }}')
  ids = [data["repository"][f"i{n}"]["id"] for n in NUMBERS]
  targets = [ids[i % len(ids)] for i in range(COUNT)]
  delay = START - time.time()
  print(f"{LABEL}: waiting {delay:.1f}s for the start time")
  if delay > 0:
    time.sleep(delay)
  total = 0
  for i in range(0, COUNT, BATCH):
    chunk = targets[i:i + BATCH]
    fields = " ".join(
      f'c{j:02d}: addComment(input: {{subjectId: "{iid}", '
      f'body: "RWF overlap test {START} {LABEL} comment {i + j}"}}) '
      f'{{ commentEdge {{ node {{ id }} }} }}'
      for j, iid in enumerate(chunk))
    secs, data, errors = graphql(f"mutation {{ {fields} }}")
    ok = sum(1 for v in data.values() if v)
    total += ok
    print(f"{LABEL} request {i // BATCH + 1} at +{time.time() - START:.1f}s: "
          f"{ok}/{len(chunk)} ok, {secs:.2f}s, total {total}")
    if errors:
      print(f"{LABEL}: {len(errors)} errors, first: {errors[0].get('message')}; stopping")
      break
  print(f"{LABEL}: {total}/{COUNT} posted")


if __name__ == "__main__":
  main()
```

**Workflow** (`.github/workflows/rwf-ci-overlap.yml`):

```yaml
name: rwf-ci-overlap

# Test: does the CI token's 80-per-minute content limit share an allowance
# with a person's login posting at the same moment?
on:
  workflow_dispatch:
    inputs:
      start:
        description: UTC epoch second to start posting
        required: true
      count:
        description: Comments to post
        default: '50'

permissions:
  issues: write
  contents: read

jobs:
  overlap:
    runs-on: ubuntu-latest
    env:
      GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      GH_REPO: ${{ github.repository }}
      START: ${{ inputs.start }}
      COUNT: ${{ inputs.count }}
    steps:
      - uses: actions/checkout@v4
      - name: Post comments from the start time
        run: |
          python3 .github/rwf-overlap.py "$GITHUB_REPOSITORY" "$START" "$COUNT" CI
```

**Started with:**

```sh
START=$(( $(date +%s) + 120 ))
gh workflow run rwf-ci-overlap.yml -R Ma-XX-oN/Disposable-001 -f start=$START -f count=50
python -I .github/rwf-overlap.py Ma-XX-oN/Disposable-001 $START 50 local
```

**Result** (start 20:11:14 UTC; CI run 45888924910; middle requests omitted):

```text
local request 1 at +3.3s: 10/10 ok, 3.30s, total 10
…
local request 5 at +15.8s: 10/10 ok, 3.03s, total 50
local: 50/50 posted

CI request 1 at +2.9s: 10/10 ok, 2.93s, total 10
…
CI request 5 at +14.9s: 10/10 ok, 2.81s, total 50
CI: 50/50 posted
```

### Conclusion

- Comments posted with CI's own token appear as `github-actions[bot]`, an
  account of type Bot, through both `gh issue comment` and GraphQL.
- Only created content counts toward the 80 a minute. Description edits (58),
  dependency unlinks and relinks (58), and closes and reopens (60) each went
  over 80 together with 30 comments in the same minute, with no rejection.
- Edits take about 0.5 s and closes or reopens about 0.68 s each, so 20 of them
  in one request exceed GitHub's 10-second request limit; 10 per request is
  safe.
- CI's own token has the same 80-per-minute content limit: comments 1–80 went
  through within 30 s, then "was submitted too quickly".
- CI's token reported 5,000 an hour for both REST and GraphQL. GitHub's
  documentation gives it 1,000 requests an hour per repository (15,000 on
  Enterprise Cloud).
- CI and a person have separate content allowances: 50 comments each, 100 in
  about 16 s, all accepted. Whether the bot's allowance is per repository or
  shared across repositories was not tested.

## GitHub: Ticket Links in Headings

**Checks:** whether GitHub links a `#<number>` ticket reference inside a
Markdown heading, as it does in ordinary text.

**Nutshell rule:** [Breakdown Note](Workflow_in_a_Nutshell.md#breakdown-note):
the note's `## Breakdown of #<ticket-id>` and `### #<ticket-id> - <title>`
headings link to the tickets.

**Ran:** against `Ma-XX-oN/Disposable-001`, on 2026-11-27 at 22:35 UTC,
through GitHub's Markdown render API in GFM mode with the repository as
context, which renders text as an issue in that repository would. Nothing was
posted.

**Command:**

```sh
gh api markdown -f mode=gfm -f context=Ma-XX-oN/Disposable-001 -f text=$'## Breakdown of #54\n\n### #55 - Second test issue\n\nDescription text.\n\n### 660.A - Placeholder\n\nMore.'
```

**Result** (link attributes shortened):

```html
<h2 dir="auto">Breakdown of <a class="issue-link js-issue-link" data-hovercard-type="issue" href="https://github.com/Ma-XX-oN/Disposable-001/issues/54">#54</a></h2>
<h3 dir="auto"><a class="issue-link js-issue-link" data-hovercard-type="issue" href="https://github.com/Ma-XX-oN/Disposable-001/issues/55">#55</a> - Second test issue</h3>
<p dir="auto">Description text.</p>
<h3 dir="auto">660.A - Placeholder</h3>
<p dir="auto">More.</p>
```

**Conclusion:** `#<number>` in a level 2 or level 3 heading becomes a ticket
link with a hover card, and a placeholder such as `660.A` stays plain text. The
breakdown note can therefore use ticket references in its headings on GitHub;
other trackers rely on `.rwf/repo/tracker` to convert the note.

## GitHub: CMD Branch Execution

**Status:** run on 2026-12-01 and 2026-12-02 (UTC; tests 14 and 15 on the
second day) on `Ma-XX-oN/Disposable-001` (public, free
plan), with the user's own credentials, real `git push --atomic` and
`gh api`.

**Checks:** that remote commands run reliably through CMD branches on GitHub:
that a CMD branch push queues a run, how long that takes, whether GitHub's
changed-file limit can hide `.rwf/ci/rwf`, that the run sees the right code,
that the wrapper's write-back neither fails nor loops, and that a client
limited to GitHub's API, such as ChatGPT's GitHub connector, can submit
commands.

**Nutshell rule:** [Remote Commands](Workflow_in_a_Nutshell.md#remote-commands),
[Pushing and Pulling](Workflow_in_a_Nutshell.md#pushing-and-pulling) and the
[CI Adapter](Workflow_in_a_Nutshell.md#ci-adapter).

**Background,** from a conversation with ChatGPT on 2026-11-30 (claims, which
the tests below check):

- ChatGPT's GitHub connector can build several commits (`create_tree`,
  `create_commit`) and move one branch to the last of them in one
  `update_ref`, with `expected_sha` as a compare-and-swap. It cannot update
  several branches atomically.
- `git push --atomic` updates several refs all or nothing, but a concurrent
  reader can see some refs updated before others.
- GitHub evaluates path filters per branch and per push: an existing branch's
  old tip against its new tip; a new branch by an ancestry-based comparison,
  considering at most 3,000 changed files. Which base it uses for a new CMD
  branch whose source commits are published in the same push is not
  documented.
- A push made with the run's own `GITHUB_TOKEN` does not trigger workflows.
- A run that works from its triggering commit (`GITHUB_SHA`) cannot race with
  the push that triggered it.

### Setup

Workflows on `main`, each logging what the run saw:

- `rwf-cmd-path`: branches `CMD-*` and paths `.rwf/ci/rwf`, the filter RWF
  would use.
- `rwf-cmd-branch`: branches `CMD-*` only, the control; it must run for
  every CMD push.
- `rwf-wrapper-conc` (branches `CMDW-*`) and `rwf-wrapper-race` (branches
  `CMDX-*`), both with paths `.rwf/ci/rwf` and `contents: write`, run a
  stand-in for the wrapper (below). `rwf-wrapper-conc` puts the job in a
  concurrency group per source branch, never cancelling; `rwf-wrapper-race`
  has no group.

The first two log `github.sha`, `github.event.before`, `created`, `deleted`
and `compare`, the CMD commit's parent, the source branch's tip on the server
when the job started (`git ls-remote`), `.rwf/ci/rwf` and `.rwf/ci/stdin`.
Source branches are named `issue.<id>.0--t`, CMD branches
`CMD-<n>-issue.<id>.0`. A Python harness pushed, then polled
`gh run list --branch` for runs created after the push and read their logs;
"queued after" is the run's `createdAt` minus the local time just before the
push, so it includes the push itself.

The wrapper stand-in, `.github/rwf-wrapper-test.sh`; its mode is the first
word of `.rwf/ci/rwf`:

```bash
#!/bin/bash
# Stand-in for RWF's remote-command wrapper, for testing its write-back from
# CI with the run's own GITHUB_TOKEN. The mode is the first word of
# .rwf/ci/rwf:
#   writeback      commit to the source branch and push it (retrying on
#                  rejection with fetch + merge), then commit cmd-results.txt
#                  to the CMD branch and push it
#   atomic-orphan  as writeback, but the source branch and the orphan
#                  rwf/UMBRELLA-test are pushed in one git push --atomic
#   stale          first an atomic push of the source branch and
#                  rwf/UMBRELLA-test with a stale lease on the orphan (must be
#                  rejected with nothing updated), then as atomic-orphan
# Prints RWFTEST lines for the test harness.
set -u
cmd_branch=$GITHUB_REF_NAME
key=${cmd_branch#*-*-}                       # CMDW-<n>-<key> -> <key>
mode=$(awk '{print $1; exit}' .rwf/ci/rwf)
git config user.name "rwf-test-ci"
git config user.email "rwf-test-ci@example.invalid"
src=$(git ls-remote --heads origin "refs/heads/$key--*" | awk '{sub("refs/heads/","",$2); print $2; exit}')
echo "RWFTEST mode=$mode cmd=$cmd_branch source=$src run=$GITHUB_RUN_ID started=$(date -u +%H:%M:%S.%3N)"

git fetch -q origin "$src" rwf/UMBRELLA-test
git checkout -q -B "$src" "origin/$src"
echo "$cmd_branch $GITHUB_RUN_ID" > "result-$GITHUB_RUN_ID.txt"
git add "result-$GITHUB_RUN_ID.txt"
git commit -q -m "test write-back from $cmd_branch (run $GITHUB_RUN_ID)"

if [ "$mode" != writeback ]; then
  git worktree add -q -B rwf/UMBRELLA-test ../umbrella origin/rwf/UMBRELLA-test
  echo "$cmd_branch $GITHUB_RUN_ID" > "../umbrella/record-$GITHUB_RUN_ID.txt"
  git -C ../umbrella add -A
  git -C ../umbrella commit -q -m "test record from $cmd_branch (run $GITHUB_RUN_ID)"
fi

if [ "$mode" = stale ]; then
  old_src=$(git rev-parse "origin/$src")
  wrong=$(git rev-parse "origin/$src")       # a sha the orphan never had
  if git push -q --atomic origin "$src" \
       --force-with-lease="rwf/UMBRELLA-test:$wrong" rwf/UMBRELLA-test 2>stale.err; then
    echo "RWFTEST stale-push=ACCEPTED (unexpected)"
  else
    git fetch -q origin "$src"
    echo "RWFTEST stale-push=rejected source-unchanged=$([ "$(git rev-parse "origin/$src")" = "$old_src" ] && echo yes || echo NO) err=$(tr '\n' ' ' < stale.err | cut -c1-160)"
  fi
fi

tries=0
while :; do
  tries=$((tries + 1))
  if [ "$mode" = writeback ]; then
    git push -q origin "$src" 2>push.err && break
  else
    git push -q --atomic origin "$src" rwf/UMBRELLA-test 2>push.err && break
  fi
  echo "RWFTEST rejected try=$tries err=$(tr '\n' ' ' < push.err | cut -c1-120)"
  [ $tries -ge 10 ] && { echo "RWFTEST gave-up"; exit 1; }
  git fetch -q origin "$src" rwf/UMBRELLA-test
  git merge -q --no-edit "origin/$src"
  if [ "$mode" != writeback ]; then
    git -C ../umbrella merge -q --no-edit origin/rwf/UMBRELLA-test
  fi
done
echo "RWFTEST pushed tries=$tries source-now=$(git rev-parse --short HEAD) finished=$(date -u +%H:%M:%S.%3N)"

git checkout -q -f "$GITHUB_SHA"
git checkout -q -B "$cmd_branch"
echo "run $GITHUB_RUN_ID: $mode done after $tries push(es)" > .rwf/ci/cmd-results.txt
# Also touch .rwf/ci/rwf, so the path filter matches: any new run would then
# come only from GITHUB_TOKEN pushes triggering workflows.
echo "# handled by run $GITHUB_RUN_ID" >> .rwf/ci/rwf
git add .rwf/ci/cmd-results.txt .rwf/ci/rwf
git commit -q -m "test cmd-results for run $GITHUB_RUN_ID"
if git push -q origin "$cmd_branch" 2>res.err; then
  echo "RWFTEST cmd-results-pushed=$(git rev-parse --short HEAD)"
else
  echo "RWFTEST cmd-results-push-FAILED err=$(tr '\n' ' ' < res.err | cut -c1-160)"
fi
```

`rwf-wrapper-conc.yml` (`rwf-wrapper-race.yml` is the same with `CMDX-*`
and without the `concurrency` block):

```yaml
name: rwf-wrapper-conc

# Test of RWF's remote-command write-back from CI, with one run per source
# branch at a time (concurrency group, never cancelling).
on:
  push:
    branches: ['CMDW-*']
    paths: ['.rwf/ci/rwf']

permissions:
  contents: write

jobs:
  key:
    runs-on: ubuntu-latest
    outputs:
      key: ${{ steps.k.outputs.key }}
    steps:
      - id: k
        run: |
          ref="${GITHUB_REF_NAME}"
          echo "key=${ref#*-*-}" >> "$GITHUB_OUTPUT"
  wrap:
    needs: key
    runs-on: ubuntu-latest
    concurrency:
      group: rwf-merge-${{ needs.key.outputs.key }}
      cancel-in-progress: false
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - run: bash .github/rwf-wrapper-test.sh
```

### Results

1. **Basic trigger.** A new CMD branch, one commit on the source tip adding
   `.rwf/ci/rwf` and `.rwf/ci/stdin`: both workflows ran, queued after
   2.3 s; `before` all zeros, `created=true`, `compare` the single CMD
   commit.
2. **The changed-file limit on one branch,** 3,100 other files on the CMD
   branch:
   - (a) the files in one commit, named to sort before `.rwf`, and
     `.rwf/ci/rwf` in a second commit: only the control ran; `compare` was
     `4d71dd2^...be99986`, both commits.
   - (b) the files and `.rwf/ci/rwf` in one commit, the files sorting before
     `.rwf`: only the control ran.
   - (c) as (b), the files sorting after `.rwf`: both ran.

   So the 3,000-file limit is real, counts all of the new branch's commits
   that are new to it, and appears to take files in path order: `.rwf/ci/rwf`
   is lost only when more than 3,000 changed files sort before it.
3. **The changed-file limit across two branches,** the source branch with an
   unpublished commit of 3,100 files sorting before `.rwf`, the CMD branch on
   its tip, both pushed in one `git push --atomic`; (a) a new source branch,
   (b) an existing one: both workflows ran in both cases, and `compare` was
   the single CMD commit. GitHub compared the new CMD branch against the
   source's new tip, so other branches in the same push don't count towards
   the CMD branch's limit.
4. **The run's snapshot.** In every run the CMD commit's parent was the
   source tip it was made from, and when the source was pushed in the same
   push, the server's source tip had already moved there when the job started
   (3a, 3b, 11c).
5. **Where the workflow file must be.** A CMD branch made from a commit
   without the workflow files (`dbd5bcc`): no run. A push to an orphan branch
   matching `CMD-*` but holding no workflow files: no run. The workflow must be
   in the pushed commit's tree; the copy on `main` doesn't count.
6. **The wrapper's write-back** with `GITHUB_TOKEN` and `contents: write`:
   - (a) `writeback`: the run pushed a commit to the source branch
     (`83ef398` to `968575b`), then `cmd-results.txt` to the CMD branch
     (`42e1b29`), each at the first try.
   - (b) `atomic-orphan`: as (a), with the source branch and the orphan
     `rwf/UMBRELLA-test` moved by one `git push --atomic` (`b3c3a05` to
     `39ea94d`).

   Neither write-back triggered another run, although the `cmd-results.txt`
   commit also changed `.rwf/ci/rwf`, so the path filter matched: a push with
   the run's own `GITHUB_TOKEN` triggers no workflow.
7. **Atomic rejection and retry.** An atomic push of the source branch and the
   orphan with a stale `--force-with-lease` on the orphan was rejected for both
   refs (`[rejected] ... (atomic push failed)`); the source stayed at
   `83ef398`. The normal atomic push then succeeded. The retry after a real
   rejection is in 8a. No merge driver was registered: the test's records are
   one new file per run, so they merge cleanly; a `tickets.csv` merge would
   need the driver registered in the wrapper's clone.
8. **Several CMD runs on one source branch,** three CMD branches from the
   same source tip in one push:
   - (a) No concurrency group (`rwf-wrapper-race`): all three ran at once.
     Run 9802 pushed first; 9800 was rejected once, 9801 twice; each fetched,
     merged both branches and retried, and all three write-backs landed
     (source `fb1e386`, orphan `e7ff752`) within 5 s of the first start. Each
     retry left a `Merge remote-tracking branch 'origin/...'` commit on the
     source branch and on the orphan (three on the source).
   - (b) Concurrency group per source (`rwf-wrapper-conc`): one run went
     ahead, one waited and then ran, and the third was **cancelled** before
     it started. GitHub keeps at most one pending run per concurrency group: a
     newer pending run replaces the older one even with
     `cancel-in-progress: false`. The cancelled CMD branch got no
     `cmd-results.txt`.

   One output detail: in 8a, run 9801's first rejected atomic push printed
   `2e8a256..edee16d rwf/UMBRELLA-test -> rwf/UMBRELLA-test` (no error mark)
   next to `! [remote rejected]` for the source. GitHub didn't apply it: the
   merge 9801 made after fetching has `71f0dc0`, run 9802's record, as its
   second parent, not `edee16d`, and run 9800's merge also took `71f0dc0`. The
   atomic push held. Judge an atomic push by its exit status, not by its
   per-ref lines.
9. **Queue latency and the retry.** 20 CMD branches pushed one at a time, two
   workflows each: 40 runs, queued after 1.5 s at least, 1.85 s median and
   2.8 s at most. Across all tests the longest was 3.6 s (2c), with
   3,100 files in the push. Re-pushing one CMD branch with `--remote 0`
   changed to `--remote 1`: both workflows ran again, with `before` the
   previous tip (`0380b99`), `created=false` and `compare` `0380b99...9cf0799`.
10. **Deleting CMD branches.** Three CMD branches deleted in one push: no run.
11. **The connector's path,** simulated with `gh api`:
    - (a) REST: a tree with `.rwf/ci/rwf` and `.rwf/ci/stdin` on the source
      tip (`git/trees`, `git/commits`), then `POST git/refs` for the CMD
      branch: both workflows ran, queued after 0.8 s, and read `stdin`.
    - (b) REST: a chain of three commits, then the CMD ref created once, at
      the last: one run per workflow, `compare` `ab70d22^...61e47db`.
    - (c) GraphQL `updateRefs` with two ref updates, advancing the source
      (`de0cc14` to `86b325f`, `beforeOid` the old tip) and creating the CMD
      branch (`beforeOid` all zeros) on the new tip: both refs moved, both
      workflows ran (queued after 1.4 s), and the job saw the source already
      at `86b325f`.
    - (d) `updateRefs` with a stale `beforeOid` on the source plus a new CMD
      ref: GraphQL returned only "Something went wrong while executing your
      query"; neither ref changed and no run started.

    So an API-only client can submit a command with one ref creation, and,
    through GraphQL `updateRefs`, can move the source branch and create the
    CMD branch atomically, which the REST `update_ref` alone can't. Whether
    ChatGPT's connector exposes `updateRefs` doesn't matter: an AI client
    submits commands through RWF's CMD protocol, not by moving branches
    itself.
12. **Many CMD branches at once.** 10 CMD branches in one push: 20 runs, all
    queued after 1.4–2.4 s.
13. **A group named from the CMD commit's message, with no extra job.** One
    job with
    `group: rwf-merge-${{ github.event.head_commit.message || inputs.parent }}`
    and `cancel-in-progress: false`, sleeping 45 s; triggered by `CMD-*`
    pushes (path `.rwf/ci/rwf`) and by `workflow_dispatch` with input
    `parent`, standing in for the timeout's dispatch:
    - (a) A CMD commit with message `issue.9131.0`: GitHub accepted the
      expression, and the job received the message as `"issue.9131.0"`
      (`toJSON`), without the trailing newline Git stores.
    - (b) Three CMD commits with message `issue.9132.0` and one with
      `issue.9133.0`, in one push: one `issue.9132.0` run ran
      (21:00:07–21:00:52), one waited and ran after it (from 21:00:57), and
      one was cancelled; the `issue.9133.0` run ran alongside the first
      (from 21:00:08).
    - (c) A CMD commit made with Git (`issue.9134.0` plus newline), then one
      made through the REST API (`issue.9134.0`, no newline) 15 s later: same
      group; the second waited until the first ended (21:02:49) and started at
      21:02:54.
    - (d) A CMD commit with message `issue.9135.0`, then a `workflow_dispatch`
      with `parent=issue.9135.0` 15 s later: same group; the dispatch waited
      until 21:04:43 and started at 21:04:50.

    So a job's group can be named from the CMD commit's message before its VM
    starts, with no extra job, and a dispatched run can join the same group
    from an input. The whole message becomes the group name, so the message
    must be the key alone. The test named its groups after a parent key; the
    Nutshell uses this mechanism for one group per issue,
    `rwf-cmd-<source-key>`, with the CMD commit's message the source key.
14. **A fresh run started from a run, with its time limit from an input.** A
    `workflow_dispatch`-only workflow with `permissions: actions: write` and
    `timeout-minutes: ${{ fromJSON(inputs.minutes) }}`. A run dispatched by
    hand (`depth=0`) ran `gh workflow run` twice with `GH_TOKEN` set to
    `github.token`, dispatching `minutes=1` and `minutes=3`, each sleeping
    120 s:
    - Both dispatches were accepted, and both runs started within 7 s, as
      `github-actions[bot]`: `GITHUB_TOKEN` can start a fresh run with no
      timer, unlike a push with it (6).
    - The `minutes=1` run was stopped after its step had run for about a
      minute (job 02:03:18–02:04:33), with the annotation "The job has
      exceeded the maximum execution time of 1m0s". Its conclusion is
      `cancelled`, the same as a run cancelled by hand; only the annotation
      tells them apart.
    - The `minutes=3` run finished its 120 s (`success`).

    So `kickstart` can hand an unfinished PRELIM to a fresh run straight away,
    with a longer time limit (at most 360 minutes on GitHub-hosted runners),
    and this works on any plan.
15. **Whether a job can see its own time limit.** A job with
    `timeout-minutes: 17` searched its environment variables, its `job`,
    `runner` and `strategy` contexts, its event payload and the jobs API
    entry for its own run. The limit appeared nowhere: the only `17` was
    `JAVA_HOME_17_X64`, and the only `timeout` matches came from the
    workflow's file name. The job's start is available: the jobs API's
    `started_at` (02:22:04, one second before the step started), and the
    `job` context's `check_run_id` identifies the job. So the workflow must
    pass the limit in itself, for example in an environment variable set from
    the same expression as `timeout-minutes`.

**Conclusions** (from the results above; the design consequences are
suggestions, not decided):

- Every CMD push queued its runs within 3.6 s, so a client can treat a
  command as not queued after a short wait (30 s would be ample) and re-push
  with `--remote <N+1>`, which triggers a fresh run.
- The path filter `.rwf/ci/rwf` is safe for RWF's CMD branches: the limit
  counts only the CMD branch's own new commits, which RWF keeps to one small
  commit on the source tip, even when the source's new commits are in the same
  push.
- The workflow file must be in the CMD commit's tree, so a branch from before
  RWF's workflow was added can't run remote commands.
- The wrapper's pushes with `GITHUB_TOKEN` need no loop protection.
- A concurrency group holds one running and one waiting run; a newer run
  cancels the waiting one, silently (8b, 13b). So a group can't serialise all
  `kickstart`s for one parent: a cancelled waiting run would lose its work,
  such as a timeout. The Nutshell therefore gives each CMD job a group of its
  own issue, `rwf-cmd-<source-key>`, named from the CMD commit's message (13),
  where `--remote`'s refusal of a second unfinished CMD branch keeps at most
  one run; and it serialises `kickstart` through the queue instead: a run
  claims the `active/` entry by writing a deadline in a compare-and-swap push
  (7, 8a), timeouts go by deadlines stored in the entry, and a run short of
  time hands the entry to a fresh run (14) whose limit it passes in, since a
  job can't see its own (15).
- Without a group, overlapping write-backs settle through fetch, merge and
  retry. The retry merges add `Merge remote-tracking branch` commits; the
  wrapper must not rebase to avoid them, since rebasing would rewrite commits
  that test evidence and version tags refer to.
- A rejected `updateRefs` gives no reason, so a client must re-read the refs to
  tell a stale `beforeOid` from other failures.

**Cleanup** (2026-12-01): the 56 test branches were deleted in one push
(`CMD-9022`…`CMD-9303-issue.9001.0`, `CMD-9031-issue.9031.0`,
`CMD-9032-issue.9032.0`, `CMD-9052-orphan`, `CMDW-*`, `CMDX-*`, the sources
`issue.90xx.x--t` and the orphan `rwf/UMBRELLA-test`; `CMD-9001`, `CMD-9021`
and `CMD-9023` were already gone in test 10). The workflows and the wrapper
stand-in were added to `main` in `fca9a6c` and `83ef398` and removed in
`5cb7cca`. Test 13's eight `CMD-913x-…` branches were deleted afterwards,
and its workflow was added in `49e379a` and removed in `17eaa57`. Test 14's
workflow was added in `5899385` and removed in `3ee7b3c`, and test 15's was
added in `7766d11` and removed in `f416807`. The run logs stay in the
repository's Actions history.

## Ticket Records: CSV Parse Time by Size

**Checks:** how long it takes to parse a `tickets.csv` file, and to scan to
one row, as the file grows.

**Nutshell rule:** [Ticket Records](Workflow_in_a_Nutshell.md#ticket-records):
records are split into files of 1,000 ticket numbers. This is a first
measurement only: it does not yet compare range files with one file per
ticket, which is still to be decided.

**Ran:** locally, in memory, with Python 3.13.1. Written on 2026-11-20; the
results below are from a rerun on 2026-11-26. The rows are realistic in size
but use the column name `claimant` (now `claim-history`) and the old
three-part version format; neither affects the timings.

**Script** (`C:/tmp/tickets-timing/timing.py`):

```python
"""Time parsing and lookup in a tickets.csv of various sizes with realistic rows."""
import csv
import io
import random
import time

CLAIMANT = ("Adrian Hawryluk;Claude;0123456789abcdef;fedcba9876543210|"
            "start~2026-11-20T14:00:00Z|pause~2026-11-20T18:30:00Z~v1.4.2-issue.786.2.0+tracked|"
            "Adrian Hawryluk;Claude;0123456789abcdef;fedcba9876543210|"
            "resume~2026-11-21T09:00:00Z|done~2026-11-21T15:00:00Z~v1.4.3|")


def make_csv(rows):
  """Build CSV text with the given number of ticket rows."""
  buf = io.StringIO()
  w = csv.writer(buf)
  w.writerow(["issue", "alias", "title", "dependencies", "state", "claimant", "bump-ver", "revision"])
  for i in range(1, rows + 1):
    deps = ";".join(str(random.randint(1, i)) for _ in range(random.randint(0, 3)))
    w.writerow([i, "", f"Implement feature number {i} with a reasonably long title",
                deps, "completed", CLAIMANT, "minor", 7])
  return buf.getvalue()


def main():
  """Report file size, full-parse time and single-ticket lookup time."""
  for rows in (1_000, 10_000, 100_000):
    text = make_csv(rows)
    start = time.perf_counter()
    table = {r["issue"]: r for r in csv.DictReader(io.StringIO(text))}
    parse = time.perf_counter() - start
    start = time.perf_counter()
    for line in io.StringIO(text):
      if line.startswith(f"{rows // 2},"):
        break
    scan = time.perf_counter() - start
    print(f"{rows:>7} rows  {len(text) / 1e6:6.1f} MB  full parse {parse * 1000:7.1f} ms"
          f"  scan to middle row {scan * 1000:6.1f} ms  ({len(table)} parsed)")


if __name__ == "__main__":
  main()
```

**Result:**

```text
   1000 rows     0.3 MB  full parse     5.4 ms  scan to middle row    0.7 ms  (1000 parsed)
  10000 rows     3.5 MB  full parse    50.1 ms  scan to middle row    7.3 ms  (10000 parsed)
 100000 rows    35.3 MB  full parse   534.0 ms  scan to middle row   75.3 ms  (100000 parsed)
```

**Conclusion:** parse time grows linearly, at roughly 5 ms and 0.35 MB per
1,000 rows. A 1,000-row range file is quick to read whole. Parsing alone is no
reason to split further; the open questions are the cost of reading many
small files and how each layout grows Git history.

## Superseded Design: One-Shot Delayed Execution on `main`

This text was removed from the Nutshell on 2026-11-26 after the
[one-shot test](#github-one-shot-scheduled-workflow-committed-by-ci) showed it
could not work. It is kept here for reference.

**Host table row:**

> | `GitHub_privateReg` | Private repositories on GitHub Free, Pro or Team, where wait timers are unavailable | A one-shot scheduled workflow committed to `main` (see [CI Adapter](Workflow_in_a_Nutshell.md#ci-adapter)) |

**CI Adapter rows for `GitHub_privateReg`:**

> - `ci delay`: Commits a one-shot scheduled workflow to `main` that runs
>   `kickstart` at the deadline; its run deletes the file. Both commits have
>   the message `RWF-WORKAROUND: delayed execution`, because GitHub only runs
>   scheduled workflows from the default branch.
> - `ci cancel`: Deletes the one-shot workflow file, in an
>   `RWF-WORKAROUND: delayed execution` commit.

**After the CI Adapter table:**

> `RWF-WORKAROUND` commits change no code, so they don't count as the parent
> moving (see [Local and Remote Done](Workflow_in_a_Nutshell.md#local-and-remote-done)).

**In the paragraph that publishes the parent (Local and Remote Done):**

> If every commit added to the parent since A is an `RWF-WORKAROUND` commit,
> redo the merge on the new tip and push again without rebuilding the PRELIM
> or rerunning tests: those commits change no code (see
> [CI Adapter](Workflow_in_a_Nutshell.md#ci-adapter)).

**For the deferred `rwf bisect`:** it would have had to skip
`RWF-WORKAROUND: delayed execution` commits on `main`'s first-parent history.

The reasoning behind the design: `main`'s first-parent history otherwise holds
only tested, tagged landing merges, so the timer commits needed a recognisable
message; and a landing push rejected only because a timer commit moved the
parent should not rebuild the PRELIM or rerun its tests.
