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
- [GitHub: Delayed Execution With an Environment Wait Timer](#github-delayed-execution-with-an-environment-wait-timer)
- [GitHub: Wait Timer on a Free Private Repository](#github-wait-timer-on-a-free-private-repository)
- [GitHub: Billing of a Sleeping Job](#github-billing-of-a-sleeping-job)
- [GitHub: One-Shot Scheduled Workflow Committed by CI](#github-one-shot-scheduled-workflow-committed-by-ci)
- [ChatGPT: Agent-Scheduled Manual-Test Timeout](#chatgpt-agent-scheduled-manual-test-timeout)
- [GitHub: Tracker API Batching and Limits](#github-tracker-api-batching-and-limits)
- [GitHub: Content Limits for Changes and for CI](#github-content-limits-for-changes-and-for-ci)
- [GitHub: Ticket Links in Headings](#github-ticket-links-in-headings)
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
