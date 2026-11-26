# Workflow in a Nutshell - Preliminary Feature Testing <!-- omit from toc -->

This document records the tests run to confirm platform behaviour that
[Workflow in a Nutshell](Workflow%20in%20a%20Nutshell.md) relies on, so that
they don't need repeating. Each test gives what it checks, the Nutshell rule
that depends on it, where and when it ran, the exact files and commands, the
results and the conclusion. The files are reproduced in full so a test can be
rerun.

It also keeps design text removed from the Nutshell after a test showed it
could not work, so that the reasoning isn't lost.

GitHub tracker timings and limits are recorded separately in
[TRACKER_GITHUB.md](TRACKER_GITHUB.md).

- [Git: Merge Driver Working Directory and Shared Configuration](#git-merge-driver-working-directory-and-shared-configuration)
- [Git: Stash Restore of Staged Changes](#git-stash-restore-of-staged-changes)
- [Git: Recomputing a Merge's Conflicts With `merge-tree`](#git-recomputing-a-merges-conflicts-with-merge-tree)
- [GitHub: Delayed Execution With an Environment Wait Timer](#github-delayed-execution-with-an-environment-wait-timer)
- [GitHub: Wait Timer on a Free Private Repository](#github-wait-timer-on-a-free-private-repository)
- [GitHub: Billing of a Sleeping Job](#github-billing-of-a-sleeping-job)
- [GitHub: One-Shot Scheduled Workflow Committed by CI](#github-one-shot-scheduled-workflow-committed-by-ci)
- [Superseded Design: One-Shot Delayed Execution on `main`](#superseded-design-one-shot-delayed-execution-on-main)

## Git: Merge Driver Working Directory and Shared Configuration

**Checks:** from which directory Git runs a custom merge driver, including
when the merge is started from a subdirectory, and whether a linked worktree
sees the clone's merge driver configuration.

**Nutshell rule:** [Merge Drivers](Workflow%20in%20a%20Nutshell.md#merge-drivers):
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

**Nutshell rule:** [Pausing a Ticket](Workflow%20in%20a%20Nutshell.md#pausing-a-ticket):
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

**Nutshell rule:** [Running Tests](Workflow%20in%20a%20Nutshell.md#running-tests),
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

## GitHub: Delayed Execution With an Environment Wait Timer

**Checks:** for the `GitHub` CI adapter's `ci delay` and `ci cancel`: whether
a workflow can be dispatched with inputs and held by an environment's wait
timer, and whether a run's own `GITHUB_TOKEN` can dispatch such a run and
cancel it while it waits.

**Nutshell rule:** [CI Adapter](Workflow%20in%20a%20Nutshell.md#ci-adapter),
`ci delay` and `ci cancel` on the `GitHub` host, used by steps 2.1, 2.2 and
4.3 of [`kickstart`](Workflow%20in%20a%20Nutshell.md#kickstart).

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

**Nutshell rule:** [Repository Adapter Scripts](Workflow%20in%20a%20Nutshell.md#repository-adapter-scripts):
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

## Superseded Design: One-Shot Delayed Execution on `main`

This text was removed from the Nutshell on 2026-11-26 after the
[one-shot test](#github-one-shot-scheduled-workflow-committed-by-ci) showed it
could not work. It is kept here for reference.

**Host table row:**

> | `GitHub_privateReg` | Private repositories on GitHub Free, Pro or Team, where wait timers are unavailable | A one-shot scheduled workflow committed to `main` (see [CI Adapter](Workflow%20in%20a%20Nutshell.md#ci-adapter)) |

**CI Adapter rows for `GitHub_privateReg`:**

> - `ci delay`: Commits a one-shot scheduled workflow to `main` that runs
>   `kickstart` at the deadline; its run deletes the file. Both commits have
>   the message `RWF-WORKAROUND: delayed execution`, because GitHub only runs
>   scheduled workflows from the default branch.
> - `ci cancel`: Deletes the one-shot workflow file, in an
>   `RWF-WORKAROUND: delayed execution` commit.

**After the CI Adapter table:**

> `RWF-WORKAROUND` commits change no code, so they don't count as the parent
> moving (see [Local and Remote Done](Workflow%20in%20a%20Nutshell.md#local-and-remote-done)).

**In the paragraph that publishes the parent (Local and Remote Done):**

> If every commit added to the parent since A is an `RWF-WORKAROUND` commit,
> redo the merge on the new tip and push again without rebuilding the PRELIM
> or rerunning tests: those commits change no code (see
> [CI Adapter](Workflow%20in%20a%20Nutshell.md#ci-adapter)).

**For the deferred `rwf bisect`:** it would have had to skip
`RWF-WORKAROUND: delayed execution` commits on `main`'s first-parent history.

The reasoning behind the design: `main`'s first-parent history otherwise holds
only tested, tagged landing merges, so the timer commits needed a recognisable
message; and a landing push rejected only because a timer commit moved the
parent should not rebuild the PRELIM or rerun its tests.
