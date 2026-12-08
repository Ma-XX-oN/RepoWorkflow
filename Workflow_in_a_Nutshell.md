# Workflow in a Nutshell <!-- omit from toc -->

This document is authoritative. Where other RWF documents conflict with it,
this document wins and the other documents are to be brought into line.

Throughout, `<ticket-id>` is a ticket's ID: either its number on the ticket
server, such as `660`, or a placeholder for a ticket that is not on the server,
such as `660.A` (see [Placeholders](#placeholders)). Where only one kind is
meant, the text says so.

- [Branching Models](#branching-models)
  - [The `develop` Branch](#the-develop-branch)
  - [Publishing](#publishing)
  - [Switching Models](#switching-models)
- [Files](#files)
  - [Branch Names](#branch-names)
  - [Claimant](#claimant)
  - [Ticket Claims](#ticket-claims)
  - [Parent Identity](#parent-identity)
  - [Version Bump](#version-bump)
  - [Ticket State](#ticket-state)
  - [Ticket Commands](#ticket-commands)
  - [Ticket Records](#ticket-records)
    - [Layout](#layout)
    - [Interface](#interface)
    - [Where the Records Live](#where-the-records-live)
    - [Ordering and Merging](#ordering-and-merging)
  - [Merge Drivers](#merge-drivers)
  - [Ticket Synchronization](#ticket-synchronization)
- [Initialisation](#initialisation)
  - [Repository Adapter Scripts](#repository-adapter-scripts)
  - [Version Update Script](#version-update-script)
  - [CI Adapter](#ci-adapter)
  - [Contact Adapter](#contact-adapter)
- [Typical Workflow](#typical-workflow)
- [Done](#done)
  - [Done Checks](#done-checks)
  - [Local and Remote Done](#local-and-remote-done)
  - [Remote Done](#remote-done)
- [Umbrella Branches](#umbrella-branches)
  - [Merge Authorisation](#merge-authorisation)
  - [PRELIM Queue](#prelim-queue)
  - [`kickstart`](#kickstart)
  - [CMD Branch Cleanup](#cmd-branch-cleanup)
- [Breaking Down a Ticket](#breaking-down-a-ticket)
  - [Graph File](#graph-file)
  - [Placeholders](#placeholders)
  - [Creating the Tickets](#creating-the-tickets)
  - [Breakdown Note](#breakdown-note)
- [Pushing and Pulling](#pushing-and-pulling)
- [Remote Commands](#remote-commands)
- [Testing](#testing)
  - [The `rwf test` Command](#the-rwf-test-command)
  - [RED/GREEN](#redgreen)
  - [Replay Tests](#replay-tests)
  - [Manual Tests](#manual-tests)
- [Pausing a Ticket](#pausing-a-ticket)
  - [Storing the Work](#storing-the-work)
  - [Restoring the Work](#restoring-the-work)
  - [Guarding a Stopped Ticket](#guarding-a-stopped-ticket)
- [Tests and Versioning](#tests-and-versioning)
  - [Version Commands](#version-commands)
  - [Running Tests](#running-tests)
  - [Merging to Parent](#merging-to-parent)
- [Commit Messages](#commit-messages)

## Branching Models

A repository uses one of two branching models, chosen with
`rwf init repo --flow` (see [Repository Adapter Scripts](#repository-adapter-scripts)):

| | `continuous` (the default) | `develop` |
| --- | --- | --- |
| Top parent of tickets | `main` | `develop` (see [The `develop` Branch](#the-develop-branch)) |
| What changes `main` | Each ticket under `main` landing, through `kickstart` or a local `done` | Only `rwf publish`, run by the repository owner (see [Publishing](#publishing)) |
| Ticket records | Only on `rwf/UMBRELLA-main` | In the code, on the code branches |
| `bump-ver` | Used when a ticket lands on `main` | Not used; `rwf publish` takes the bump |

In both, a ticket's `start` never commits to `main`, so `main` can be
protected by the Git host.

- **`continuous`** lands every ticket whose tests pass, and keeps ticket-record
  commits out of the code's history. `main`'s protection has to let RWF's
  landings through: the CI's identity, and whoever is permitted a local
  `done` into `main`.
- **`develop`** is git-flow's development branch. Tickets land on `develop`,
  and `main` changes only when the owner publishes, so `main` can be
  restricted to the owner. The ticket records travel with the code, so a
  checkout of old code shows them as they were.

Where the records live, and where each change to them is committed, is under
[Where the Records Live](#where-the-records-live).

### The `develop` Branch

`develop` exists only in the `develop` model. Like `main`, it is not a
ticket: it has no row in the ticket records and no ticket on the ticket
server, and `develop` is its own key. Its UMBRELLA branch is
`rwf/UMBRELLA-develop`, which, like `rwf/UMBRELLA-main`, is never deleted (see
[Umbrella Branches](#umbrella-branches)).

`rwf init repo --flow develop` creates `develop` from `main`, starting with the
identity commit `RWF-BRANCH: develop RWF-PARENT: main (<main's version>)` (see
[Parent Identity](#parent-identity)). Tickets that would otherwise have `main`
as their parent have `develop` instead.

`develop`'s version is `X.Y.Z-develop.0.R.0`, read as an issue branch's would
be with `develop` in place of `issue.<P>` (see
[Tests and Versioning](#tests-and-versioning)):

| Part | Meaning |
| --- | --- |
| `X.Y.Z` | The last published version, the version on `main`. |
| `0` (the `Q` place) | Always 0: `develop` has no rounds, and `X.Y.Z` already changes at every publish. Kept so the version has the same shape as any other. |
| `R` | The landings on `develop` since the last publish. |
| `0` (the `S` place) | Always 0: `develop`'s parent, `main`, only moves when `develop` itself is published, so `develop` is never reintegrated onto a moved parent. Kept for the same reason. |

A landing on `develop` sets its version with `version next-parent`, as for any
umbrella (`R+1`). After a publish, `develop`'s `version.txt` holds the
published `X.Y.Z` alone, which `version current` reads as
`X.Y.Z-develop.0.-1.0`, so the next landing gives `R` = 0.

### Publishing

```text
rwf publish (patch|minor|major)
```

`rwf publish` releases `develop` to `main`. Only the repository owner, the
claimant in `.rwf/repo/owner.txt`, may run it, and only in the `develop`
model. It:

1. Sets `develop`'s version to `main`'s version incremented by the given
   bump, as `X.Y.Z` alone, and commits it with
   `RWF-VERSION: umbrella next (<develop's version> into <main's version>)`.
2. Merges `develop` into `main`, with `main` as the first parent and Git's
   default merge message (see [Commit Messages](#commit-messages)).
3. Tags the merge `vX.Y.Z`.
4. Pushes `main`, `develop` and the tag in one atomic push.

### Switching Models

A repository starts in the `continuous` model unless `rwf init repo` is given
`--flow develop`. Running `rwf init repo --flow develop` on a `continuous`
repository switches it once:

1. It refuses if any ticket whose parent is `main` is `active`, since its
   identity commit names `main` as the parent and cannot change. Those
   tickets finish first; new work then starts under `develop`.
2. It creates `develop` (see [The `develop` Branch](#the-develop-branch)) and
   `rwf/UMBRELLA-develop`.
3. It copies the ticket records from `rwf/UMBRELLA-main` into the code on
   `develop`, in one `RWF-TICKETS` commit.

The model is not stored anywhere: a repository is in the `develop` model when
its `rwf/UMBRELLA-develop` branch exists, as a ticket is an umbrella when its
UMBRELLA branch exists. The records' earlier history stays on `rwf/UMBRELLA-main`, linked to the code
by the version in each `RWF-TICKETS` message (see
[Commit Messages](#commit-messages)).

## Files

RWF uses the following repository files, umbrella-branch files and
worktree-local files.

```text
<repository>/
├── .rwf/
│   ├── version.txt
│   ├── tickets/                     (develop model only)
│   │   └── <id-range>.csv
│   ├── umbrellas/
│   │   ├── <ticket-id>.md
│   │   └── to-tickets/
│   │       └── <ticket-id>.md
│   ├── repo/
│   │   ├── ci
│   │   ├── tracker
│   │   ├── version-update
│   │   ├── contact
│   │   ├── owner.txt
│   │   └── tracker-users.csv
│   └── ci/
│       ├── rwf                      (CMD branches only)
│       ├── stdin                    (CMD branches only)
│       ├── stdout                   (CMD branches only)
│       ├── stderr                   (CMD branches only)
│       ├── exit-code                (CMD branches only)
│       ├── testers.txt
│       ├── tests.json
│       ├── tests-replay.json
│       ├── tests-replay/
│       ├── manual-test-timeout.txt
│       ├── conflict-resolution-timeout.txt
│       ├── duration-sample-window.txt
│       └── test-results/
│           └── <id-range>/<test-id>.md
└── RepoWorkflow
    ├── rwf
    ├── tickets
    ├── version
    └── repo/
        ├── GitHub/
        │   ├── ci
        │   ├── tracker
        │   ├── version-update
        │   └── contact
        └── GitHub_privateReg/
            └── ci

rwf/UMBRELLA-<parent-key>         (orphan branch, one per merge destination)
└── .rwf/
    ├── tickets/                     (rwf/UMBRELLA-main, continuous model only)
    │   └── <id-range>.csv
    ├── merge-authorise.csv
    ├── cmd-clean/
    │   └── <CMD-branch>
    └── ci/
        └── queue/
            ├── active/
            ├── queued/
            ├── waiting/
            └── timed-out/

<worktree-git-dir>/
└── rwf/
    └── last-paused.txt

<git-common-dir>/
└── rwf/
    └── locks/
        └── <parent-key>.lock
```

`<worktree-git-dir>` is the directory returned by Git for this checkout's
administrative files: normally `.git`, or the associated worktree Git directory
for a linked worktree. These local files are not committed or shared between
worktrees. A worker operating directly through the Git host does not require them.

`<git-common-dir>` is Git's common directory for the clone, shared by all its
worktrees (`git rev-parse --git-common-dir`). Its files are not committed.

| File | Purpose |
| --- | --- |
| `.rwf/version.txt` | The definitive repository version, one line, read and written only through `RepoWorkflow/version`. See [Version commands](#version-commands). |
| `.rwf/tickets/<id-range>.csv` | Ticket records, one file per range of 1,000 ticket numbers, read and written only through `RepoWorkflow/tickets`: on the code branches in the `develop` model, and only on `rwf/UMBRELLA-main` in the `continuous` model. See [Ticket records](#ticket-records) for the layout. In this document, `tickets.csv` means these files collectively. |
| `.rwf/umbrellas/<ticket-id>.md` | Breakdown of a ticket into child tickets. Kept for as long as any of its placeholders remains; placeholders may be permanent. See [Breaking down a ticket](#breaking-down-a-ticket). |
| `.rwf/umbrellas/to-tickets/<ticket-id>.md` | A breakdown file whose conversion into tickets is pending; finished by a later `to-tickets` or `done --remote`. See [Creating the tickets](#creating-the-tickets). |
| `.rwf/repo/*` | Repository adapter scripts and the repository owner. See [Repository adapter scripts](#repository-adapter-scripts). |
| `.rwf/repo/tracker-users.csv` | Maps each claimant's `<user>` to their tracker handle, for `@` mentions, and marks the account that delegates manual tests. See [Contact Adapter](#contact-adapter). |
| `.rwf/ci/tests.json` | Catalogue of permanent tests, automatic and manual, including each ticket's RED/GREEN tests. See [Testing](#testing). |
| `.rwf/ci/tests-replay.json` | Catalogue of replay tests. See [Replay Tests](#replay-tests). |
| `.rwf/ci/tests-replay/` | Replay test files. Permanent test sources stay wherever the repository's test harness expects them. |
| `.rwf/ci/rwf` | Arguments for the RWF command submitted to CI. Exists only on CMD branches. |
| `.rwf/ci/stdin` | Standard input for that CI command, if it has any. Exists only on CMD branches. See [Remote Commands](#remote-commands). |
| `.rwf/ci/stdout`, `.rwf/ci/stderr`, `.rwf/ci/exit-code` | Standard output, standard error and exit code of that CI command, committed together in one commit and one push. Exist only on CMD branches. See [Remote Commands](#remote-commands). |
| `.rwf/ci/testers.txt` | Accepted tester identities. Everyone is currently trusted; the list is not enforced. |
| `.rwf/ci/manual-test-timeout.txt` | How long the queue's active ticket waits for manual results, in `[[h:]m:]s` format. The minimum is one hour, and a lower value is invalid; an absent, empty or invalid value means one hour, with a warning. Timeout is not test failure. See [Manual Tests](#manual-tests). |
| `.rwf/ci/conflict-resolution-timeout.txt` | How long the queue's active ticket waits for its owner to resolve a merge conflict with the parent (see [`kickstart`](#kickstart)), in the same format and with the same minimum and default as `manual-test-timeout.txt`. |
| `.rwf/ci/duration-sample-window.txt` | How many of each test's most recent `duration:` records `kickstart` uses to estimate run times (see [PRELIM Queue](#prelim-queue)). Absent, empty or invalid means 10. |
| `.rwf/ci/test-results/<id-range>/<test-id>.md` | The latest result of each test for the branch's current code, one file per test, in ranges of 1,000 ticket numbers taken from the test's ID. Earlier results are in Git history. See [Testing](#testing). |
| `rwf/UMBRELLA-<parent-key>` | Orphan branch holding the merge authorisations, the PRELIM merge queue and the CMD branches awaiting cleanup for one merge destination; in the `continuous` model, `rwf/UMBRELLA-main` also holds the ticket records. See [Umbrella branches](#umbrella-branches). |
| `RepoWorkflow/tickets` | The only interface for reading and changing ticket records. See [Ticket records](#ticket-records). |
| `RepoWorkflow/version` | The only interface for reading and changing `.rwf/version.txt`. See [Version commands](#version-commands). |
| `<git-common-dir>/rwf/locks/<parent-key>.lock` | Lock file for local `done` into that parent, shared by all worktrees in the clone. See [Done](#done). |
| `<worktree-git-dir>/rwf/last-paused.txt` | Line stack of arguments for `rwf resume <ticket-id> [<addendum>]`. Pause appends an entry after successfully checkpointing work. Argumentless resume uses the last entry and removes it only after successful resume. Explicit resume removes its matching entry while preserving the others. |

Each test-result file starts with the title line
`# Testing <test-name> on issue.<ticket-id>.<Q>.<R>.<S>[-<addendum>]`, naming
the test, the implementation that ran it and the version it tested (see
[Testing](#testing)). A new test version deletes all the files (see
[Running Tests](#running-tests)), so they only describe the branch's current
code. They need no merge driver: `version align` copies the parent's files
before a PRELIM merge, so that merge sees no difference in them, and the
landing merge only brings in the PRELIM's.

The current ticket is derived from the current RWF branch name (issue or
PRELIM branch). There is no `current-ticket.txt` or separate persisted
current-ticket selection.

### Branch Names

An issue branch is named `issue.<ticket-id>.<round>[-<addendum>]--<title>`, where
`<title>` is the ticket's title made safe for a branch name: lowercase words
joined by hyphens, with punctuation removed. The first `--` separates the
stable key `issue.<ticket-id>.<round>[-<addendum>]` from the title. An addendum may not
contain `--`; the title may.

`<round>` is the ticket's round, the `Q` of its version (see
[Tests and Versioning](#tests-and-versioning)): `0` when the ticket is first
started, incremented each time it is reopened. It is always present, so the
first round of ticket 9 is `issue.9.0` and of placeholder `660.A` is
`issue.660.A.0`.

RWF identifies a branch only by its stable key; the title is there for people
reading branch lists. When the ticket's title changes, the branch is renamed
to the new title: locally with `git branch -m`, and on the server by the next
`rwf push`, in one atomic push that creates the new name and deletes the old
(see [Pushing and Pulling](#pushing-and-pulling)). This is plain Git, so it
needs no adapter and works on any host. Renaming changes no commit.

Everything that refers to a branch uses its stable key, never the full name:
identity commits, `rwf/UMBRELLA-<parent-key>`, `CMD-<cmd-number>-<source-key>`, `PAUSE-<issue-key>`
and `ABORT-<issue-key>` branches,
`last-paused.txt` entries and queue entries. `main` and `develop` are their own
keys. A PRELIM branch is named after the ticket's version instead (see
[Done](#done)).

The UMBRELLA branches are under `rwf/` (`rwf/UMBRELLA-…`) because they are
orphans: they share no history with the code and hold only RWF's own state
(see [Umbrella Branches](#umbrella-branches)). They are still ordinary
branches, so a default clone fetches them, and a Git host's rule on `rwf/**`
can protect them all, for example against deletion. Every other branch RWF
uses starts from the code's history and is not under `rwf/`: issue, PRELIM
and `develop` branches, a CMD branch (which starts at its source branch's
tip), and a PAUSE or ABORT branch (which starts at the issue branch's tip and
holds stored work).

When a ticket completes, its PRELIM branches are retired: their names are
deleted, and nothing else. Their commits stay in the history, reachable
through the landing merge, and the landing merge's message still names the
PRELIM (see [Commit Messages](#commit-messages)).

### Claimant

A claimant identifies who is doing a piece of work: the person, and the AI
acting for that person if there is one. It is written:

```text
<claimant> = <user>[;<agent-name>;<chat-id>[;<session-id>]]
```

| Part | Meaning |
| --- | --- |
| `<user>` | The person under whom the work is done. Required. |
| `<agent-name>` | The AI doing the work for that person, such as `Claude`, `Claude Code`, `Codex` or `ChatGPT`. |
| `<chat-id>` | The AI conversation the work happens in. Given together with `<agent-name>`. |
| `<session-id>` | The AI session, where the AI exposes one. Optional. |

Without the AI parts, the claimant is the person alone. The parts are not
separate columns or fields; the claimant is always handled as this one value,
with normal CSV quoting where it is stored in a CSV file.

Commands always take a claimant as this one value. A command acting for
whoever runs it takes:

```text
[--claimant <claimant>]
```

Without it, the claimant is the user alone, from `git config --get user.name`
in the target repository; if there is no non-blank user, the command fails
before changing anything. An AI, and a worker operating only through the Git
host, supplies `--claimant` explicitly. The claimant is always the person and
AI doing the work, never the CI runner that executes a remote request.

The value contains `;`, which shells treat as a command separator, so it must
be quoted, for example `--claimant "Adrian Hawryluk;Claude;c1;s1"`.

Where a command names someone else, it takes the same value, for example
`--tester <claimant>`, `rwf init repo --owner <claimant>` and
`.rwf/repo/contact <ticket-id> <claimant>...`.

Claimants are recorded in the ticket's `claim-history` column (see
[Ticket records](#ticket-records)), in `merge-authorise.csv`, in
`.rwf/repo/owner.txt`, and with each test result. Comparisons, such as whether
`resume` is run by the same claimant, compare the whole value.

### Ticket Claims

```text
rwf start <ticket-id> [<addendum>] [--claimant <claimant>] [--reopen]
```

`start` claims the ticket for the [claimant](#claimant) running it, recording
the claimant and the time the work started in the ticket's `claim-history`
column (see [Ticket records](#ticket-records)).

The claim is the `start` recorded in the ticket records, committed and pushed
before the issue branch is made: on the parent in the `develop` model, or on
`rwf/UMBRELLA-main` in the `continuous` model (see
[Where the Records Live](#where-the-records-live)). The push is a
compare-and-swap: if someone else changed the records first, it is rejected,
the server's copy is fetched and merged with the merge driver, and the push is
retried; if the merge finds the ticket already claimed, the `start` is refused
(see [Ordering and Merging](#ordering-and-merging)). The issue branch is then
made from the parent and published using atomic create-if-absent semantics,
so competing creation of the same branch cannot overwrite the winner either.
`start` fails if the branch already exists; an existing branch is re-entered
with `resume`, and another worker's claim is taken over only with `reclaim`
(see [Ticket commands](#ticket-commands)).

`start --reopen` starts a new round of a completed ticket. It fails if the
ticket has never been started or is not `completed`. The new round is the
number of times the ticket has been completed, counted from the `done` triples
in its `claim-history`. It creates the new round's issue branch from the
ticket's parent, or, if the parent has been retired, from its nearest ancestor
that is still open. Tickets that depend on the reopened ticket are left alone.
Without `--reopen`, `start` fails on a ticket that has ever been completed,
with instructions to use `start --reopen`.

`start` never contacts the ticket server; it works from the local
`tickets.csv`, so it works offline. To start from fresh server data, run
`rwf issue <ticket-id> from-tickets replace` first (see
[Ticket synchronization](#ticket-synchronization)).

If any of the ticket's dependencies are incomplete, `start` and `resume` still
proceed, but warn that a speculative ticket is being started or resumed and
list the incomplete dependencies.

If the claimant's `<user>` has no row in `.rwf/repo/tracker-users.csv`, `start`
still proceeds, but warns, for example:

```text
No tracker handle for `Adrian Hawryluk`. Add a `<user>,<tracker-handle>,` line to `.rwf/repo/tracker-users.csv`, where `<user>` is `Adrian Hawryluk`.
```

The value given for `<user>` uses CSV quoting if the name requires it, and the
trailing comma leaves the `role` column blank (see
[Contact Adapter](#contact-adapter)). `start` also warns if no row has the
`tester` role, since requests for manual tests would then reach no tester.

An addendum is an explicitly justified replacement implementation, not an
ordinary parallel claim or an automatic workaround for an existing claim.
The superseded implementation must stop progressing and must not reach `done`;
`merge-authorise.csv` prevents it from merging (see
[Umbrella branches](#umbrella-branches)). The optional addendum precedes the
options.

### Parent Identity

`start` creates the issue branch from the current branch. The first commit on
the new branch is an empty identity commit whose message is:

```text
RWF-BRANCH: <issue-branch-key> RWF-PARENT: <parent-branch-key> (<parent's version>)
```

for example `RWF-BRANCH: issue.9.0 RWF-PARENT: issue.5.0 (4.0.0-issue.5.0.-1.0)`.
`<parent's version>` is what `version current` prints on the parent at the
branch point (see [Version commands](#version-commands)). Both keys are stable
keys (see [Branch names](#branch-names)), so renaming a branch for a title
change does not affect them. Git does not record which branch a branch was
created from, so RWF recovers the parent from this commit: walk the branch's
first-parent history and read `RWF-PARENT` from the identity commit whose
`RWF-BRANCH` equals the branch's key.
If the ticket has an `alias`, the identity commit may name the branch by its
placeholder instead (see [Breaking down a ticket](#breaking-down-a-ticket)).
The identity commit's first parent is the exact commit the branch was created
from. Missing, duplicate or malformed identity commits fail rather than guess.

A ticket's parent is always its nearest enclosing umbrella, never the ticket
that depends on it. A ticket that is not part of an umbrella has the top
parent as its parent: `main` in the `continuous` model, `develop` in the
`develop` model (see [Branching Models](#branching-models)). A nested
umbrella's parent is its own enclosing umbrella.
Dependencies between tickets in the same umbrella only control the order in
which they become eligible to start; they never make one ticket the parent of
another.

Dependencies also decide where umbrellas sit. A ticket's code only reaches
another branch by merging into it, so if a ticket in umbrella `B` depends on a
ticket in umbrella `A`, `A` must merge into `B`: `A` must be a descendant of
`B`. A dependency on a ticket outside the dependant's enclosing umbrella's
subtree can never be satisfied there, and validation reports it so the umbrellas
can be rearranged or the dependency lifted to the level where they meet.

### Version Bump

The `bump-ver` column holds `patch`, `minor` or `major`: how the stable version
is incremented when the ticket merges into `main`. It is only relevant to
tickets whose parent is `main`; a child merging into an umbrella never merges
into `main` itself, so its `bump-ver` is ignored and may be blank. In the
`develop` model no ticket's parent is `main`, so `bump-ver` is never used;
`rwf publish` is given the bump instead (see [Publishing](#publishing)). On the ticket
server it is recorded as a label (for example `bump-ver:minor`). The server is
authoritative: `from-tickets` pulls it, and `to-tickets` never pushes it. As
with any field, a change to a claimed ticket is only accepted with the
claimant's `--override` (see [Ticket records](#ticket-records)).

For a ticket whose parent is `main`, a blank `bump-ver` is an error. `start`
warns loudly about it. `done` stops with an error before doing anything else,
including before submitting a remote request when invoked as
`rwf done --remote`.

The one exception is a reopened ticket whose parent is now `main`, for example
because its umbrella has been retired (see [Ticket Claims](#ticket-claims)). A
blank `bump-ver` is then treated as `patch`, with a warning, since a reopen
fixes or finishes work that has already shipped. A `bump-ver` label set on the
ticket server still overrides it.

### Ticket State

The `state` column holds one of four values:

| State | Meaning |
| --- | --- |
| `not_started` | No work has started. |
| `active` | Set by `start`, by `start --reopen` of a `completed` ticket, and by `resume` or `reclaim` after an abort; work is underway. A pause leaves it `active`. |
| `completed` | Set by `done` when the ticket merges. Only `completed` satisfies a dependency. |
| `aborted` | Set by `abort`. The branch still exists but work has stopped and the claim is released. |

Progress Graph status is derived from the stored state and the states of the
ticket's dependencies, and is never stored:

| Stored state | Dependencies all `completed` | Progress Graph status |
| --- | --- | --- |
| `completed` | n/a | ♥ Done |
| `active` | yes | ◐ In progress |
| `active` | no | ◑ Speculative |
| `not_started` or `aborted` | yes | ○ Not started |
| `not_started` or `aborted` | no | 🧱 Blocked |

State is synchronized with the ticket server in both directions (see
[Ticket synchronization](#ticket-synchronization)). How each state is
represented depends on the tracker; for example, on GitHub:

| RWF state | GitHub |
| --- | --- |
| `not_started` | Open, unassigned |
| `active` | Open, assigned |
| `completed` | Closed as completed |
| `aborted` | Closed as not planned |

### Ticket Commands

```text
rwf start   <ticket-id> [<addendum>] [--claimant <claimant>] [--reopen]
rwf pause   [<store>] [--do-it-anyway] [--push]
rwf resume  [<ticket-id> [<addendum>]] [--claimant <claimant>] [--push]
rwf reclaim <ticket-id> [<addendum>] [--claimant <claimant>] [--push]
rwf abort   [<store>] [--do-it-anyway] [--push]
rwf done    …
rwf claimant
```

where `<store>` selects the work `pause` and `abort` store (see
[Pausing a Ticket](#pausing-a-ticket)):

```text
[--staged] [--modified] [--untracked [<file>...]] [--all] [-u|--include-untracked] [-a]
```

`<claimant>` is defined under [Claimant](#claimant). When optional arguments
are omitted:

| Omitted | Commands | Meaning |
| --- | --- | --- |
| `<addendum>` | `start`, `resume`, `reclaim` | The normal issue branch, with no addendum. |
| `--claimant` | `start`, `resume`, `reclaim` | The user alone, from `git config --get user.name` (see [Claimant](#claimant)). |
| `<store>` | `pause`, `abort` | `--staged --modified`: staged and unstaged changes to tracked files, as plain `git stash` stores. |
| `<ticket-id>` | `resume` | The last entry in `<worktree-git-dir>/rwf/last-paused.txt`. Only a local `pause` adds entries, so after an `abort`, or when run with `--remote`, `<ticket-id>` is required. |

`pause` and `abort` act on the ticket of the current branch. `reclaim` always
needs `<ticket-id>`, since the ticket is usually someone else's.

`claimant` shows the current claimant of the current branch's ticket: the
first triple's claimant in its `claim-history`, or `none` if the ticket has
never been claimed or its newest triple was stopped by `abort`. It changes
nothing.

| Command | Requires | Effect |
| --- | --- | --- |
| `start` | `not_started`, never claimed | New triple; state `active`. |
| `start --reopen` | `completed` | New round; new triple; state `active`. |
| `pause` | Work in progress | Selected work stored on `PAUSE-<issue-key>`; triple stopped by `pause`; state stays `active`. |
| `resume` | Stopped by a pause or abort, and the identity matches the last claimant | New triple; state `active`. |
| `reclaim` | Stopped by a pause or abort, and the identity differs from the last claimant | New triple for the new claimant; state `active`. |
| `abort` | Work in progress | Selected work stored on `ABORT-<issue-key>`; triple stopped by `abort`; state `aborted`; claim released. |
| `done` | See [Done](#done) | Triple stopped by `done` with the merged version; state `completed`. |

`resume` with a different identity fails with instructions to use
`rwf reclaim`, and `reclaim` with the same identity fails with instructions to
use `rwf resume`.

`pause` and `abort` store the selected work on a separate branch,
`PAUSE-<issue-key>` or `ABORT-<issue-key>`, and never move the issue branch
(see [Pausing a Ticket](#pausing-a-ticket)). `resume` and `reclaim` tell
whether the work was paused or aborted from which of these branches exists.
That branch is canonical, because it holds what is needed to restore the work.
The triples in `tickets.csv` are history; if the newest triple's stop
disagrees with the branch, RWF warns and uses the branch.

A completed ticket cannot be resumed or reclaimed: its branch has merged and
its PRELIM and possibly its umbrella have been retired. Further work on it
starts a new round with `start --reopen` (see [Ticket claims](#ticket-claims)).
`done` on a completed ticket is an error.

### Ticket Records

#### Layout

Ticket records are stored in `.rwf/tickets/<id-range>.csv`, one file per range
of 1,000 ticket numbers (`0-999.csv`, `1000-1999.csv`, …). A placeholder such
as `660.A` is stored in its ticket number's file. Each file is a CSV file with
a header row and these columns, in this order:

| Column | Contents |
| --- | --- |
| `issue` | The ticket ID: a ticket number, or a placeholder such as `660.A` (see [Placeholders](#placeholders)). |
| `alias` | The placeholder the ticket was started under before it received its ticket number; otherwise blank. |
| `title` | The ticket's title. The ticket server is authoritative. |
| `dependencies` | The IDs of the ticket's direct dependencies, sorted and separated by `;`. Blank means none. |
| `state` | `not_started`, `active`, `completed` or `aborted` (see [Ticket state](#ticket-state)). |
| `claim-history` | The ticket's work history, described below. Blank means the ticket has never been claimed. |
| `bump-ver` | `patch`, `minor`, `major`, or blank (see [Version bump](#version-bump)). |
| `revision` | A counter starting at 0, incremented whenever an accepted change alters the record. Hidden from `tickets list`. |

Fields use normal CSV quoting when their contents require it.

The `claim-history` column is a sequence of triples, newest first, each field
ending in `|`:

```text
<claimant>|<start-kind>~<time>|[<stop-kind>~<time>~v<version>[+staged][+tracked][+untracked]]|<older triple>…
```

- `<claimant>` is the [claimant](#claimant) who did that work.
- `<start-kind>` is `start`, `resume`, `reclaim` or `reopen`; `<stop-kind>`
  is `done`, `pause` or `abort`. Times are UTC ISO 8601.
- The stop field is empty while the work is ongoing.
- `tickets stop` records what `version current` prints (see
  [Version commands](#version-commands)).
- `+staged`, `+tracked` and `+untracked` say what the `PAUSE-` or `ABORT-`
  branch stored: staged changes, unstaged changes to tracked files, and
  untracked (including ignored) files respectively. A branch with nothing
  stored has none of them.

The current claimant is the first triple's claimant, unless that triple was
stopped by `abort`, which releases the claim.

#### Interface

RWF commands never read or write the ticket files directly. They go through
`RepoWorkflow/tickets`, which owns the file format, validation, ownership
checks, state transitions and revisions, so the storage can change later
without changing its callers:

```text
tickets add (<id> <alias> <title> <dependencies> <bump-ver>)...
tickets start (start|resume|reclaim|reopen) <claimant>
tickets stop (done|pause|abort) [--staged] [--tracked] [--untracked]
tickets list [<id>...]
tickets update (<id> <alias> <title> <dependencies> <bump-ver>)... [--override]
```

- `add` creates records with state `not_started`, an empty claimant and
  revision 0. The whole batch is validated first (duplicate IDs, unknown
  dependencies, cycles); if any record is invalid, none are added.
- `start` adds a new triple to the ticket being started, resumed or
  reclaimed, with the current UTC time, enforcing the same rules as the `rwf` command of that name (see
  [Ticket commands](#ticket-commands)). `<claimant>` is defined under
  [Claimant](#claimant). It fails if the newest triple
  is still open or `<claimant>` is empty.
- `stop` fills in the newest triple's stop field and sets the state:
  `completed` for `done`, `aborted` for `abort`, unchanged for `pause`. It
  fails if there is no open triple. It is run from the ticket's or its
  umbrella owner's branch, and only records the transition; when it is
  appropriate to call is decided by the workflow.
- `list` shows `<id>,<alias>,<title>,<dependencies>,<state>,<claim-history>,<bump-ver>`
  for the given tickets, or for every ticket. The revision is not shown.
- `update` changes metadata for one or more tickets, atomically. It does not
  change state or claimant. A change to a claimed ticket is rejected unless
  `--override` is given from the claimant's branch.

Writing identical data does not increment a record's revision. Ownership
checks compare the current claimant, the first triple's `<claimant>`, and
treat a ticket whose
newest triple was stopped by `abort` as unclaimed. These are cooperative
checks to prevent mistakes, not security.

RWF commands map onto these operations:

| RWF command | `tickets` operation |
| --- | --- |
| `start` | `tickets start start` |
| `start --reopen` | `tickets start reopen` |
| `resume` | `tickets start resume` |
| `reclaim` | `tickets start reclaim` |
| `pause` | `tickets stop pause` |
| `abort` | `tickets stop abort` |
| `done` | `tickets stop done` |
| `umbrella make` | `tickets add` |
| `issue … from-tickets` | `tickets update` |

#### Where the Records Live

Every change to the records is its own commit,
`RWF-TICKETS: <last-issue-version> (<ticket-op>)`, or
`RWF-TICKETS: <last-umbrella-version> (<ticket-op>)` for a `start` or `reopen`,
where `<ticket-op>` names the change (see [Commit Messages](#commit-messages)). Where the records live, and so where
those commits are made, depends on the branching model (see
[Branching Models](#branching-models)):

| Change | `<ticket-op>` | `develop` model: records in the code | `continuous` model: records on `rwf/UMBRELLA-main` |
| --- | --- | --- | --- |
| `start`, `start --reopen` | `start <issue-key>`, `reopen <issue-key>` | On the parent, before the issue branch is made from it, so the new branch carries the record | On `rwf/UMBRELLA-main` |
| `resume`, `reclaim`, `pause`, `abort` | `resume`, `reclaim`, `pause`, `abort` | On the issue branch | On `rwf/UMBRELLA-main` |
| `done` | `done` | On the PRELIM that lands, so the record arrives with the landing merge | On `rwf/UMBRELLA-main`, pushed in the same atomic push as the landing |
| `umbrella make` | `add`: all the children it adds, with the breakdown file `.rwf/umbrellas/<ticket-id>.md` | One commit on the umbrella's branch, holding the new records and the breakdown file | Two commits with the same message, in dependency order: the breakdown file on the umbrella's branch first, then the records on `rwf/UMBRELLA-main` |
| Preparing a conversion of placeholders into tickets (see [Creating the Tickets](#creating-the-tickets)) | `preconvert`: only the breakdown files change | One commit on the umbrella's branch | One commit on the umbrella's branch |
| Converting placeholders into tickets (see [Creating the Tickets](#creating-the-tickets)) | `convert`: one per conversion run, for every ID it replaced, with the changed `.rwf/umbrellas/**/*.md` files | One commit on the umbrella's branch, holding the updated records and breakdown files | Two commits with the same message, in dependency order: the records on `rwf/UMBRELLA-main` first, then the breakdown files on the umbrella's branch |
| `from-tickets` | `update` | On the current branch | On `rwf/UMBRELLA-main` |
| Switching to `develop` | `migrate` | On `develop` (see [Switching Models](#switching-models)) | — |

The version, with the branch's addendum, links the record to that branch's
tags: the ticket's own version for its own changes, and the parent's for a
`start` or `reopen`, since the ticket's branch doesn't exist yet, for example
`RWF-TICKETS: issue.5.0.-1.0 (start issue.9.0)`.

When one change needs commits on more than one branch, they are made in
dependency order: what is depended on first, what depends on it afterwards.
The side that defines the IDs comes first: the breakdown file defines a new
breakdown's placeholders, and the ticket server's numbers reach the records
before the breakdown files that use them. So even a state seen halfway, for
example by someone fetching between the two, never refers to something that
isn't there yet. RWF still pushes such commits together (see
[Pushing and Pulling](#pushing-and-pulling)).

In the `continuous` model, `rwf/UMBRELLA-main` is pushed with a
compare-and-swap, like the queue (see [PRELIM Queue](#prelim-queue)). A
rejected push is followed by a fetch and a merge of the server's copy with the
merge driver, and the push is retried; an ownership conflict refuses the
change. The records are read from the local `rwf/UMBRELLA-main`, fetched first
when possible.

#### Ordering and Merging

Rows are kept sorted by ticket ID, comparing the dot-separated parts in turn:
the first part (the ticket number) numerically, and each later part (a
placeholder) by length and then alphabetically. For example: `659`, `660`,
`660.A`, `660.B`, `660.B.A`, `660.AA`, `661`. Each breakdown therefore sits
directly under its ticket.

The records are split into files of 1,000 ticket numbers so that each change
rewrites only a small file in Git history, and so that
operations on part of the graph, such as one ticket's dependency closure, an
umbrella's breakdown or the dependencies of `waiting/` entries, read only the
files holding the IDs involved.

Divergent copies of `tickets.csv`, for example from two clones, are reconciled
by a Git merge driver (see [Merge drivers](#merge-drivers)), row by row rather
than line by line. A row added on either side is placed by its ID. It compares
base, ours and theirs record by record:

| Situation | Result |
| --- | --- |
| Different tickets changed | Both changes kept |
| Same ticket, identical contents | Accepted, revision unchanged |
| Same ticket, same claimant, different revisions | Higher revision wins |
| Same ticket, same claimant, same revision, different contents | Error |
| Same ticket, two different claimants | Error: ownership conflict |

A claim made offline is provisional. When the worker reconnects, the claim must
be established against the shared record; if another claimant already holds
the ticket, the offline work cannot be integrated as that ticket's work.

### Merge Drivers

The ticket files are merged by RWF's own Git merge driver. `rwf init` writes
the committed `.gitattributes` entry naming it, on the branches that hold the
records: the code branches in the `develop` model, `rwf/UMBRELLA-main` in the
`continuous` model:

```text
/.rwf/tickets/*.csv                  merge=rwf-tickets
```

Git takes the command behind a driver name only from local configuration,
never from the repository, because a merge driver is an arbitrary command. So
each clone's `.git/config` needs:

```ini
[merge "rwf-tickets"]
	name = RWF ticket records (per-ticket merge)
	driver = RepoWorkflow/rwf merge-driver tickets %O %A %B %P
```

Git runs the driver from the top of the working tree, wherever the merge was
started, so the relative command resolves to the clone's own pinned
RepoWorkflow; linked worktrees share the clone's configuration (see
[preliminary feature testing](Workflow_in_a_Nutshell_-_preliminary_feature_testing.md#git-merge-driver-working-directory-and-shared-configuration)). `%O`, `%A` and `%B` are temporary files holding the common
ancestor's, our and their versions; the driver writes the merged result into
`%A`. `%P` is the file's path in the repository, used in messages. The driver
exits 0 on success and non-zero on a conflict. `rwf merge-driver` is an
internal command, not shown in help or completion.

Without the configuration, Git silently falls back to an ordinary text merge.
So `rwf init bash` registers the driver, and before any RWF operation that can
merge (a pull, building a PRELIM, the remote wrapper's push retry), RWF checks
the entry. If it is missing or differs from what it should be, RWF removes only
its own `merge.rwf-tickets` section and adds the correct one, leaving the rest
of the configuration untouched. The
remote-command wrapper does the same on each CI VM before running a command. A
plain `git pull` in a clone where RWF has never run is not protected.

### Ticket Synchronization

```text
rwf issue [<ticket-id>...] to-tickets (compare|replace (all|dependencies|placeholders)...) [--depth <depth>] [ticket-dependencies]
rwf issue [<ticket-id>...] from-tickets (compare|replace) [ticket-dependencies] [--override]
```

`to-tickets` pushes `tickets.csv` to the ticket server and `from-tickets`
pulls from it, both through `.rwf/repo/tracker`. `compare` shows the
differences, including placeholders that would be converted into tickets, and
changes nothing; `replace` applies them.

- `to-tickets` pushes the named tickets' state, dependency links and
  RWF-START and RWF-STOP comments, and converts placeholders into tickets on
  the server, with their titles, descriptions and dependencies.
  `replace all` does everything; `replace dependencies` limits it to
  dependency links and `replace placeholders` to converting placeholders. It
  never pushes titles or `bump-ver`; the server is authoritative for both.
  Dependency links are only pushed between tickets that are on the server; a
  link to or from a placeholder stays in `tickets.csv`.
- `from-tickets` pulls titles, dependencies, `bump-ver` and state, through
  `tickets update`. A change to a claimed ticket is reported and rejected
  unless `--override` is given from the claimant's branch. A title change
  renames the ticket's branches (see [Branch names](#branch-names)).

For `to-tickets`, each `<ticket-id>` may be a ticket number or a placeholder;
without one, the current ticket is used. `--depth` is how many levels of
placeholders below each named ticket are converted: by default 1 for a ticket
number (its direct placeholder children) and 0 for a placeholder (only that
placeholder). Placeholders deeper than that, and any never converted, stay
placeholders, which may be permanent (see [Placeholders](#placeholders)). A
converted placeholder becomes a ticket under its nearest ancestor on the
server, even if its own parent is still a placeholder.

For `from-tickets`, each `<ticket-id>` must be a ticket number, since a
placeholder has nothing on the server to pull; without one, the nearest ticket
at or above the current one that has a number is used: for `660.A` or
`660.A.B` that is 660.

`ticket-dependencies` also includes every ticket the named tickets depend on,
through every level, for example the whole breakdown under an umbrella.

When `to-tickets` pushes the `active` state, it assigns the ticket to the
account running the push. It also posts one comment for every start and stop
recorded in the `claim-history` triples that is not already on the ticket, as
separate comments in ascending time order, never posting a duplicate:

```text
RWF-START                             RWF-STOP

Issue: #<ticket-id>                   Issue: #<ticket-id>
Claimant: <claimant>                  Claimant: <claimant>
Action: START|RESUME|RECLAIM|REOPEN   Action: DONE|PAUSE|ABORT
Time: <UTC time>                      Time: <UTC time>
Branch: <branch-key>                  Branch: <branch-key>
Parent: <parent-branch-key>           Parent: <parent-branch-key>
                                      Version: v<version>[+staged][+tracked][+untracked]
                                      Merge: <merge-commit-sha>   (DONE only)
```

The times come from the triples, which record when each start and stop
happened, so comments posted later, after offline work, still show the right
times. When `to-tickets` pushes the `completed` state, it also closes the
ticket.

`start` and local `done` never contact the ticket server. `done --remote`
runs in CI with server access, so it synchronizes the ticket as part of
completion.

Lane selection, lane settings/diagnostics, the Lifecycle Graph and workspace
registry/claim files are excluded from this simplified workflow. Progress
Graphs remain. There is no separate workflow `state.json`, PRELIM checkpoint
store or engine-version file. Additional persistent information requires a
specific workflow purpose and must not duplicate information available from
Git or the existing files.

## Initialisation

### Repository Adapter Scripts

RWF calls repository-owned scripts in `.rwf/repo/` for
repository/provider-specific work:

| Script | Responsibility |
| --- | --- |
| `.rwf/repo/ci` | CI setup, run status and delayed execution. See [CI Adapter](#ci-adapter). |
| `.rwf/repo/tracker` | All ticket-server operations: read, list, create, update and comment on tickets, and synchronize titles, dependencies, `bump-ver` labels and state with `tickets.csv`. Nothing more. The GitHub implementation's limits are in [TRACKER_GITHUB.md](TRACKER_GITHUB.md). |
| `.rwf/repo/version-update` | Copies the version in `.rwf/version.txt` into the repository's own files, as appropriate for the repository. `.rwf/version.txt` is definitive; a repository that keeps no version in its own files does nothing here. It never commits, never moves `HEAD` or any ref, and leaves nothing changed on failure. Installed from a default Python script (see [Version Update Script](#version-update-script)). See [Version commands](#version-commands). |
| `.rwf/repo/contact` | `contact <ticket-id> <claimant>...` notifies those claimants about that ticket, with the message read from stdin. See [Contact Adapter](#contact-adapter). |
| `.rwf/repo/owner.txt` | Not a script: contains the claimant identity of the repository owner, who is contacted for merges into `main` and, in the `develop` model, is the only one who may run `rwf publish`. |

Branch updates need no adapter: a push of a merge result to the parent is
rejected by Git unless it fast-forwards the parent's current tip.

RepoWorkflow ships example adapters for each supported host under
`RepoWorkflow/repo/<host>/`. For GitHub there are two:

| Host | For | Delayed execution (`ci delay`) |
| --- | --- | --- |
| `GitHub` | Public repositories, and private ones on GitHub Enterprise | An environment wait timer, which is not billed |
| `GitHub_privateReg` | Private repositories on GitHub Free, Pro or Team, where wait timers are unavailable | To be decided (see [preliminary feature testing](Workflow_in_a_Nutshell_-_preliminary_feature_testing.md#github-one-shot-scheduled-workflow-committed-by-ci)) |

`GitHub_privateReg` holds only its own `ci`; the other adapters come from
`GitHub`. The user picks the host; RWF does not detect the repository's plan.
Adapters are installed with:

```text
rwf init repo [--owner <claimant>] [--edit-version-update] [--flow continuous|develop] [<host> [--change] [--ci|--tracker|--contact]...]...
```

where each `<host>` is a directory under `RepoWorkflow/repo/`, and:

- `--flow` chooses the branching model (see
  [Branching Models](#branching-models)). The default, on first
  initialization, is `continuous`. `--flow develop` on a `continuous`
  repository switches it, once (see [Switching Models](#switching-models)).
- `--ci`, `--tracker` and `--contact` after a host take only those adapters
  from it; a host with none of them supplies all its adapters. For example,
  `rwf init repo GitHub GitHub_privateReg --ci` takes the tracker and contact
  adapters from `GitHub` and the CI adapter from `GitHub_privateReg`.
- `--change` applies to the host before it. Giving a host for adapters that are
  already installed fails loudly with instructions to add `--change`, which
  replaces just those adapters.
- `--owner` writes the repository owner's claimant identity to
  `.rwf/repo/owner.txt`. `--owner` alone updates the owner without touching the
  adapters.
- `--edit-version-update` opens `.rwf/repo/version-update` in the editor (see
  [Version Update Script](#version-update-script)).

On first initialization a host and `--owner` are both required. Without a host,
it fails, listing the hosts available under `RepoWorkflow/repo/` and pointing
to the documentation on adding a host.

### Version Update Script

`.rwf/repo/version-update` is specific to each repository, not to a host. On
first initialization, `rwf init repo` installs this default Python script, and
`--edit-version-update` opens it later:

```python
#!/usr/bin/env python3
"""Copy the version in .rwf/version.txt into this repository's own files.

RWF runs this after every version change. Write apply() to update whatever
files hold the version (package.json, a source constant, ...). Do not commit:
RWF commits the change. On failure, leave every file unchanged and exit non-zero.

ver is a dict:
  ver['ver']                        the whole version, e.g. '4.1.0-issue.9.0.2.1'
  ver['X'], ver['Y'], ver['Z']      the stable version, as ints
  ver['P'], ver['Q'], ver['R'], ver['S']
                                    the issue part, as ints; None on a stable
                                    version such as '4.1.0'
"""

def apply(ver):
  pass  # Example: replace the version string in a file with ver['ver'].
```

The rest of the script reads `version.txt`, builds the dict and calls
`apply()`; a repository only writes `apply()`.

### CI Adapter

`.rwf/repo/ci` provides:

| Command | What it does | `GitHub` | `GitHub_privateReg` |
| --- | --- | --- | --- |
| `ci install` | Writes the host's CI configuration. Run by `rwf init repo`. | A workflow that runs the remote wrapper when a CMD branch is pushed, in concurrency group `rwf-cmd-<source-key>` named from the CMD commit's message; a workflow that runs `kickstart` with the time limit it is given; the daily CMD cleanup; a timeout workflow; and environments whose wait timers are the conflict and manual-test timeouts. Every job passes its time limit to RWF in `RWF_TIMEOUT_MINUTES`, set from the same value as its `timeout-minutes` | The same, without the environments |
| `ci status <CMD-branch>` | Prints the run's state (queued, running, succeeded or failed) and its link. Used by `rwf remote-status` and `--poll`. | Workflow-runs API | Same |
| `ci run-link` | Inside a CI run, prints that run's link, for the test evidence's `runner:` field. | From the run's environment variables | Same |
| `ci deadline` | Inside a CI run, prints the time, in UTC, at which the host will cut the run off. Used by steps 2.1.1, 2.3, 3 and 4.2 of [`kickstart`](#kickstart). | The job's `started_at` from the REST API, plus `RWF_TIMEOUT_MINUTES` | Same |
| `ci kickstart <parent-key> <time-limit>` | Starts a fresh run of `rwf umbrella kickstart <parent-key>` now, with a time limit of `<time-limit>` (`[[h:]m:]s`). Used by step 4.2 of [`kickstart`](#kickstart). | Dispatches the `kickstart` workflow with `GITHUB_TOKEN`; its `timeout-minutes` and `RWF_TIMEOUT_MINUTES` come from the input | Same |
| `ci delay <parent-key> <issue-key>` | Arranges for `rwf umbrella kickstart <parent-key>` to run once after the active entry's conflict or manual-test deadline. Used by steps 4.1 and 4.3 of [`kickstart`](#kickstart). | Dispatches the timeout workflow with those two inputs; its job waits out the matching environment's wait timer, then runs `kickstart` | To be decided |
| `ci cancel <parent-key> <issue-key>` | Cancels that pending run. Used by steps 2.1.1 and 2.2.1 of [`kickstart`](#kickstart). | Cancels the waiting run | To be decided |

The `GitHub` adapter's behaviour was confirmed by testing, and the designs
tried for `GitHub_privateReg` failed; both are recorded in
[Workflow in a Nutshell - preliminary feature testing](Workflow_in_a_Nutshell_-_preliminary_feature_testing.md).

### Contact Adapter

```text
contact <ticket-id> <claimant>...
```

`.rwf/repo/contact` notifies people through the tracker, so no email address or
other contact detail is ever stored in the repository, where it could be
scraped. It posts one comment on the ticket, containing the message read from
stdin. A placeholder has no ticket on the tracker, so for a placeholder such as
`746.A.G` the comment goes on the ticket its number starts with, `746`, and
names `746.A.G`. The comment:

- `@` mentions each recipient's tracker handle, looked up by the claimant's
  `<user>` in `.rwf/repo/tracker-users.csv`. The tracker then notifies them
  however each person has chosen, by email or otherwise.
- states each recipient's full claimant, so an AI reading the ticket can tell
  from `<agent>`, `<chat-id>` and `<session-id>` whether the message is for
  it. Only the `<user>` part is mentioned, since an AI has no tracker account.
- says what happened and what to do next, with a link to the CI run
  (`ci run-link`).

`.rwf/repo/tracker-users.csv` is a CSV file with a header row and the columns
`user`, `tracker-user` and `role`, one row per account, sorted by `user`.
`role` is blank, or `tester` for the account that requests for manual tests
are sent to. Tracker handles are already public on the tracker.

Mark a single account as `tester`, so that a request pings one handle and
nobody else. It should be a bot or AI that picks a free tester and passes the
request on; how it does that is outside RWF. On GitHub such an account is a
machine account: owned by one person, used only for automated tasks, and,
since GitHub needs a unique email address per account, signed up with a
plus address such as `you+rwf-bot@gmail.com`, which still reaches the
owner's inbox. A project without a bot can mark a single person as `tester`
instead. Whoever runs the tests reports them with `--tester <claimant>`, so the
evidence records the real tester, not the delegating account. If no row has the
`tester` role, the request is still posted on the ticket, without a mention,
saying that manual tests are needed but no tester is registered, and RWF warns;
`rwf start` warns earlier. A `<user>` with no row is named in the comment
without a mention, and RWF warns; `rwf start` warns earlier (see
[Ticket Claims](#ticket-claims)). A notification that cannot be delivered is
reported in the CI log and the CMD branch's `.rwf/ci/stderr`, but never fails
the RWF step that sent it.

Notification below means a comment through `.rwf/repo/contact`.
Repository initialization follows:

```
<user> <system> <repo-dir> (<git-branch>)
$ repoworkflow/rwf init  # initialises RWF files.  Will state how to init for current shell.
To initialise the rwf command for bash, execute this command:

  source <(repoworkflow/rwf init bash)

<user> <system> <repo-dir> (<git-branch>)
$ source <(repoworkflow/rwf init bash)  # initialises auto selection of rwf command and tab completion

<user> <system> <repo-dir> RWF (<git-branch>)
$ 
```

`<user> <system> <repo-dir>` is the regular bash prompt. `(<git-branch>)` is
from git's prompt setup.  RWF doesn't have to do anything with those. Note that
`<repo-dir>` can be any directory within the repo's directory.

The first part initiates the state of the repo in terms of RWF.  That sets up
the skeleton set of files for the repo. `rwf init` is idempotent: if the RWF
file skeleton is already set up, it does nothing.

The second part allows calling the rwf command anywhere in the main repo.
So if `rwf` is called from within `<repo-dir>/some/path`, it'll still call
`<repo-dir>/repoworkflow/rwf`.

The `RWF` in the prompt shows that the bash hooks are active.

## Typical Workflow

```
<user> <system> <repo-dir> RWF (<git-branch>)
$ rwf start <ticket-id> [<addendum>] [--claimant <claimant>] [--reopen]

<user> <system> <repo-dir> RWF (issue.<ticket-id>.<round>[-<addendum>]--<title>)
$ # branch made from <git-branch>, starting with its identity commit

<user> <system> <repo-dir> RWF (issue.<ticket-id>.<round>[-<addendum>]--<title>)
$ # Optionally (more mandatory than optional), agent creates the RED test and
  # adds `issue.<ticket>-[manual-]-<description>` to `tests.json`, and any
  # `issue.<ticket>-replay--<description>` to `tests-replay.json`.

<user> <system> <repo-dir> RWF (issue.<ticket-id>.<round>[-<addendum>]--<title>)
$ rwf test RED # must fail

<user> <system> <repo-dir> RWF (issue.<ticket-id>.<round>[-<addendum>]--<title>)
$ # agent implements task

<user> <system> <repo-dir> RWF (issue.<ticket-id>.<round>[-<addendum>]--<title>)
$ rwf test GREEN # must succeed, if not go back to "agent implements task"

<user> <system> <repo-dir> RWF (issue.<ticket-id>.<round>[-<addendum>]--<title>)
$ rwf test [--automatic|--manual|--replay] [all | children | family | <test-id>...] # optional.  If not run, will be run on `done`.

<user> <system> <repo-dir> RWF (issue.<ticket-id>.<round>[-<addendum>]--<title>)
$ rwf push

<user> <system> <repo-dir> RWF (issue.<ticket-id>.<round>[-<addendum>]--<title>)
$ rwf done --remote

<user> <system> <repo-dir> RWF (issue.<ticket-id>.<round>[-<addendum>]--<title>)
$ rwf parent

<user> <system> <repo-dir> RWF (<git-branch>)
$ # back at starting branch
```

`rwf parent` switches to the current branch's parent, as recorded by its
identity commit. It is only permitted when Git can switch branches without
complaint.

## Done

```text
rwf done [--stop-on-fail] [--remote [--poll [<interval> ...]]]
```

A parent is merged into **either** locally **or** through the server queue,
never both: each side checks before it starts, and if both still run, whichever
publishes its merge first wins (see [Local and Remote Done](#local-and-remote-done)).
Agents working on separate machines merge through the server.

### Done Checks

Both forms first run these checks:

1. If the parent is `main`, fail loudly if the ticket's `bump-ver` is blank.
2. Check the ticket's state in the ticket records: at destination parent tip A
   in the `develop` model, or on `rwf/UMBRELLA-main` in the `continuous` model
   (see [Where the Records Live](#where-the-records-live)). If the ticket is
   already completed, report an error and stop.
3. Check that the ticket's claimant is authorised to merge into the parent by
   the parent's `merge-authorise.csv` (see [Umbrella branches](#umbrella-branches)).
   If not, fail with an error and contact the parent branch's claimant, or the
   repository owner when the parent is `main` or `develop`. Nothing is queued
   or held. Once `merge-authorise.csv` is updated, running `done` again is
   accepted.
4. Check that the ticket's dependencies are `completed` in the same ticket
   records.

### Local and Remote Done

**Local `done`** merges directly, bypassing the queue. It refuses if any
dependency is incomplete, and it refuses if the parent's `UMBRELLA` branch has
anything in `waiting/`, `queued/`, `active/` or `timed-out/`, because that
parent is being merged on the server. Otherwise it runs step 4 of the
[`kickstart` procedure](#kickstart) on its own ticket, as a local run.

Before checking the queue, local `done` fetches the parent's `UMBRELLA` branch
when it can. Offline, it uses the last fetched copy and warns that the check may
be out of date. An overlap this check cannot see is still safe: if the server
merges first, `rwf push` of the local merge is rejected and local `done` must
rebuild against the new tip; if the local merge is pushed first, the server's
active entry rebuilds when its own push is rejected.

Local `done` takes an OS file lock on
`<git-common-dir>/rwf/locks/<parent-key>.lock` before reading the parent's tip,
and holds it through PRELIM creation, testing and the conditional parent update.
Another local `done` into the same parent waits for the lock, then reads the
parent's new tip. The OS releases the lock when the process holding it ends,
including after a crash, so no separate cleanup is needed.

**`done --remote`** submits the ticket to the parent's queue. If any
dependency is incomplete, the client adds a `waiting/` entry itself, without
starting CI. Otherwise CI adds the ticket to `queued/`, unless it is already
present, and runs `rwf umbrella kickstart <parent-key>` in the same VM.

`--stop-on-fail` is forwarded to testing and recorded in the queue entry (see
[PRELIM queue](#prelim-queue)).

A ticket's first PRELIM is created from its issue branch, merging with the
parent if it advanced since the issue branch's initial branch point. After
that, whenever the parent's tip has moved, a new PRELIM is created merging the
latest parent with the latest PRELIM. Fixes go on the latest PRELIM. For each
ticket, only the latest PRELIM is ever considered for testing and merging. Older
PRELIMs are ignored, even when the latest fails; RWF never falls back to an
older one.

When creating a new PRELIM, RWF does the following on the issue branch for the
first PRELIM, or on the latest PRELIM otherwise:

1. Execute `version align`:
   1. Make sure there are no modifications to tracked files.
   2. Remember `X.Y.Z` in the current `version.txt`.
   3. Take `P` and `Q` from the branch name.
   4. If the current branch is an issue branch, then:
      1. If `version.txt` contains `issue.<P>.<Q>.`, then take `R` and `S`
         from `version.txt`.
      2. Else, `R` is `-1`, and `S` is `1` if going to merge off of a new
         umbrella tip or `0` if using the same tip.
   5. Else, if `version.txt` contains `issue.<P>.<Q>.`, then take `R` and `S`
      from `version.txt`.
   6. Else:
      1. Take `R` from the branch name.
      2. `S` is `S` from the branch name + (`1` if going to merge off of a new
         umbrella tip, or `0` if using the same tip).
   7. Make the variable `PrelimBranch`
      `"PRELIM-issue.<P>.<Q>.<R>.<S>[-<addendum>]"` using the values above, for
      example `PRELIM-issue.9.0.2.0`.
   8. If `R != -1`, then:
      1. Copy `version.txt` and `.rwf/ci/test-results/` from the parent's
         current tip to the current branch, replacing the branch's own.
      2. Execute `version-update`.
      3. Commit with the message
         `RWF-VERSION: umbrella align (from <last-issue-version>)`, where
         `<last-issue-version>` is what `version current` printed before
         step 8.1, with the branch's addendum (see
         [Commit Messages](#commit-messages)), unless no change is detected.
2. Create the branch with the `PrelimBranch` name, merging with the parent's
   new tip if it is different from where the current branch was branched
   from. When merging, the PRELIM starts at the parent's tip and merges in the
   current branch, so the parent is its first parent. The merge keeps Git's
   default message (see [Commit Messages](#commit-messages)).

Because both sides of the merge carry the parent's version, the merge only
conflicts where the code does. The ticket's own version is set again when its
next test starts (see [Running Tests](#running-tests)).

In the examples below, issue 9 merges into its umbrella, issue 5. Each node
stands for its code, version and test-evidence commits collapsed into one, with
any tag on the last of them. `vX-iP.R.S` stands for `vX.Y.Z-issue.P.Q.R.S` with
`Q` = 0, and `PRELIM-iP.R.S` for `PRELIM-issue.P.Q.R.S`.

The simplest case, where the umbrella has not moved:

```text
ver tag added:                v4-i5.0.0
                                   ↓
umbrella 5:      u1 ------------- u2
                  \              /
PRELIM-i9.-1.0:    \ p1.0 -- p1.1
                    \ |        ↑
issue 9:             i1        |
                               |
ver txt added:             v4-i9.0.0
ver type tag:               SUCCESS
```

- `i1` is the implementation, never tested.
- `p1.0` is `i1` itself: the umbrella has not moved, so the PRELIM is created
  directly at `i1`, with no merge. It is named after the inferred version
  `-1.0`, so nothing needs aligning.
- `p1.1` is the first test. `R` goes from `-1` to `0`, giving `v4-i9.0.0`,
  which passed.
- `u2` is the merge into the umbrella, and the umbrella's first version,
  `v4-i5.0.0`.

A longer example, where the umbrella moves and tests fail:

```text
ver tag added:     v4-i5.0.0             v4-i5.1.0                            v4-i5.2.0    v4-i5.3.0
                        ↓                    ↓                                     ↓           ↓
umbrella 5:      u1 -- u2 ----------------- u3 ---------------------------------- u4 -------- u5
                  \     \                    \                                     \         /
PRELIM-i9.4.0:     \     \                    \                                   p3.1 -- p3.2
                    \     \                    \                                   /        ↑
PRELIM-i9.2.1:       \     \                   p2.1 -- p2.2 ---- p2.3 -- p2.4 -- p2.5       |
                      \     \                  /        ↑          ↑               ↑        |
PRELIM-i9.2.0:         \    p1.1 -- p1.2 -- p1.3        |          |               |        |
                        \   /         ↑                 |          |               |        |
issue 9:                i1-i4         |                 |          |               |        |
                                      |                 |          |               |        |
ver txt added:                    v4-i9.2.1         v4-i9.3.0  v4-i9.3.0     v4-i9.4.0    v4-i9.4.1
ver type tag:                        FAIL             no tag     no tag        no tag      SUCCESS

ver type tag reason:                 Test             CI run      Build      Manual test
                                   failure            failure    failure       timeout
                                                                 due  to      or  build
                                                                bad merge      failure
                                                                              due to CI
                                                                                setup
```

- `i1`–`i4` is the implementation; `i4` passed its tests as `v4-i9.2.0`.
- `p1.1` is the first merge, needed only because `u2` was added.
- `p1.2` is the test with the merge, which failed.
- `p1.3` is the fix.
- `p2.1` is the next merge with the umbrella, needed only because `u3` was
  added.
- `p2.2` did not build due to CI execution failure.
- `p2.3` did not build: a bad merge caused a build failure.
- `p2.4` is the fix.
- `p2.5` was tested, but the manual tests timed out or bad CI setup/intermittent
  failure. No merge was needed, since nothing was added after `u3`.
- `p3.1` is the next merge with the umbrella, needed only because `u4` was
  added.
- `p3.2` passed. Before merging into the umbrella, the version is updated to
  `v4-i5.3.0`.

`i1`–`i4` blown up, showing the tests on the issue branch:

```text
issue 9:              i1 -------- i2 -------- i3 -------- i4
                       ↑           ↑           ↑           ↑
ver txt added:    v4-i9.0.0    v4-i9.1.0     reused    v4-i9.2.0
ver type tag:        FAIL       no tag        FAIL      SUCCESS
```

- `i1` is the first implementation, which failed.
- `i2` is a changed implementation whose tests could not run, for example
  because of an infrastructure failure, so it is `incomplete` and has no tag.
- `i3` reruns the tests with no code change since `i2`, so it reuses
  `v4-i9.1.0`. It failed.
- `i4` is a changed implementation, which passed.

The test results decide the outcome and its tag, by the highest-precedence
result present:

| Results present | Tag | Outcome |
| --- | --- | --- |
| any `incomplete` | none | author contacted, removed from `active/` |
| any `failed` | `v<version>-CI-FAIL` | author contacted, removed from `active/` |
| any `skip-as-failed`, no `failed` | `v<version>-CI-SKIP-FAIL` | author contacted, removed from `active/` |
| any `skip-as-succeeded`, no failures | `v<version>-CI-SKIP` | merged; the merge is tagged likewise with the parent's new version |
| only `succeeded` | `v<version>` | merged; the merge is tagged likewise with the parent's new version |

Every tag is created when testing ends; `CI-FAIL` and `CI-SKIP-FAIL` block the
merge. A local run reports the failure and stops instead of contacting anyone.

Update the parent only if it still points to A. Locally, Git
provides this atomic check and update through `git update-ref
refs/heads/<parent> <C> <A>`. On the server, the parent and its `UMBRELLA`
branch are published together in one `git push --atomic`, each with
`--force-with-lease` on the tip it was built from: either both advance or
neither does. In the `continuous` model the same push also carries
`rwf/UMBRELLA-main` with the ticket's `done` record (see
[Where the Records Live](#where-the-records-live)), so the landing and its
record arrive together or not at all. If another integration advances the parent, recheck the
destination ticket state, reconstruct against its new tip and rerun the
invalidated tests before retrying.
Never merge first and roll back afterward. Local completion must also respect
any worktree using the parent: a ref update alone does not update that
worktree's index or files.

If moving to the tip of the parent fails, the agent is notified through
`contact`, so that they can run `rwf pull`, fix the merge on the latest
`PRELIM-issue.<ticket-id>.<Q>.<R>.<S>[-<addendum>]` by way of `rwf fix
<ticket-id> [<addendum>]`, optionally test it, push it with `rwf push` and then
run `rwf done --remote` to have the remaining tests executed.

Test results are only used for validation when the tester is trusted. For now,
everyone is trusted. Security work is deferred.

If remaining tests done on server show failure, the agent will be notified
through `contact`, or the agent can look at the test results using `rwf test
results issue.<ticket-id> [--remote [--poll [<interval> ...]]]`.  Without
`--remote` it reports the local test results.  On test failure, just like merge
failure, agent will edit the latest
`PRELIM-issue.<ticket-id>.<Q>.<R>.<S>[-<addendum>]`, push it with `rwf push` and
then submit `rwf done --remote`.

`rwf fix <ticket-id> [<addendum>]` makes it easy to come back to the latest
PRELIM branch. E.g.

```
<user> <system> <repo-dir> RWF (<git-branch>)
$ rwf pull

<user> <system> <repo-dir> RWF (<git-branch>)
$ rwf fix <ticket-id> [<addendum>]

<user> <system> <repo-dir> RWF (PRELIM-issue.<ticket-id>.<Q>.<R>.<S>[-<addendum>])
$ # <Q>.<R>.<S> are the latest ones.

<user> <system> <repo-dir> RWF (PRELIM-issue.<ticket-id>.<Q>.<R>.<S>[-<addendum>])
$ rwf test results  # optionally look at the test results locally.

<user> <system> <repo-dir> RWF (PRELIM-issue.<ticket-id>.<Q>.<R>.<S>[-<addendum>])
$ # do fixes.

<user> <system> <repo-dir> RWF (PRELIM-issue.<ticket-id>.<Q>.<R>.<S>[-<addendum>])
$ rwf push

<user> <system> <repo-dir> RWF (PRELIM-issue.<ticket-id>.<Q>.<R>.<S>[-<addendum>])
$ rwf done --remote
```

A ticket authorised by the parent's `merge-authorise.csv` (see step 3 of
[Done Checks](#done-checks)) can use local `rwf done`, offline, instead of
`rwf push` and `rwf done --remote`, provided the parent's queue is empty (see
[Local and Remote Done](#local-and-remote-done)).

After successful integration, retire the ticket's PRELIM branches (delete
their names; see [Branch Names](#branch-names)), delete the CMD branches whose source is the ticket's issue or PRELIM branches, and retain
test evidence in repository history. The CMD branch running the current `done
--remote` is kept so `rwf remote-status` can still read its result, and is
recorded for deletion as per the cleanup rules (see [CMD Branch
Cleanup](#cmd-branch-cleanup)). `done --remote` then synchronizes the completed
ticket with the ticket server. Local `done` does not contact the ticket server;
the completion is pushed by the next `to-tickets` (see [Ticket
synchronization](#ticket-synchronization)). Report any unfinished tag creation
or PRELIM retirement explicitly. Retrying these finishing steps must not merge
the ticket again.

### Remote Done

Remote commands are the local commands wrapped (see
[Remote Commands](#remote-commands)). `rwf done --remote` is the exception
whose behaviour differs: it goes through the parent's queue rather than
merging directly, and it notifies through `.rwf/repo/contact`.

When manual tests are needed, `kickstart` notifies the `tester` accounts with
`contact` (see [Contact Adapter](#contact-adapter)) and sets up the timeout. The
tester pulls the PRELIM branch with `rwf pull` and runs the manual tests with
`rwf test --manual [--tester <claimant>] [--machine <info>]`, reports `rwf test
succeeded` or `rwf test failed` for each, pushes the results with `rwf push` and
submits `rwf done --remote`, which runs `kickstart` again. This is the only
reason a further `rwf done --remote` is needed.

## Umbrella Branches

Every merge destination (parent branch) has an orphan branch named
`rwf/UMBRELLA-<parent-key>`. Being an orphan, it shares no history with the
code and can never be merged into it. `main` is treated as an implicit
umbrella and has `rwf/UMBRELLA-main`; in the `develop` model, so is `develop`,
with `rwf/UMBRELLA-develop`. In the `continuous` model, `rwf/UMBRELLA-main`
also holds the ticket records (see
[Where the Records Live](#where-the-records-live)).

A ticket becomes an umbrella when `rwf umbrella make` creates its UMBRELLA
branch (see [Breaking down a ticket](#breaking-down-a-ticket)); the existence
of that branch is the only record that the ticket is an umbrella. RWF's
initialisation always creates `rwf/UMBRELLA-main`. `rwf/UMBRELLA-develop` is
created only when the `develop` model is set up, by
`rwf init repo --flow develop`. All use atomic create-if-absent.

When the umbrella ticket itself completes, its `done` errors if anything remains
in its queue. Otherwise it cleans up its tickets' CMD branches as per the
cleanup rules (see [CMD Branch Cleanup](#cmd-branch-cleanup)) and then deletes
its UMBRELLA branch. `rwf/UMBRELLA-main` and `rwf/UMBRELLA-develop` are never
deleted.

An UMBRELLA branch whose name contains a placeholder is renamed when the
placeholder is replaced by a ticket ID, along with the ticket's own branches,
in the same way as for a title change (see [Branch names](#branch-names)).

### Merge Authorisation

`.rwf/merge-authorise.csv` on the UMBRELLA branch lists which tickets may
merge into that parent. It is a CSV file with a header row and these columns,
in this order:

| Column | Contents |
| --- | --- |
| `ticket-id` | The ticket ID: a ticket number, or a placeholder such as `660.A` (see [Placeholders](#placeholders)). Required. |
| `alias` | The placeholder the row was created with, once `ticket-id` has been replaced by the ticket number; otherwise blank. |
| `addendum` | The addendum of the implementation authorised. Blank means the normal implementation, without an addendum. |
| `claimant` | The [claimant](#claimant) authorised. Blank means whoever is the ticket's current claimant. |

Fields use normal CSV quoting when their contents require it. Each row
authorises one ticket, and a ticket appears at most once, so only one
implementation of it can merge. Rows are sorted by `ticket-id` in the same order as the ticket records
(see [Ticket records](#ticket-records)). A ticket with no row is not authorised
to merge into this parent.

`done` checks the ticket's current claimant in `tickets.csv`, not the identity
of whoever invokes `done`, so a tester submitting `done --remote` after
recording manual results is accepted. A placeholder in `ticket-id` is replaced
by the ticket number when the ticket is created on the tracker, and the
placeholder moves to `alias`. A row with `ticket-id` `660.A` in one copy of the
file and a row with `ticket-id` `812` and `alias` `660.A` in another are
therefore recognised as the same row, so copies made before and after the
ticket was created can still be matched.

### PRELIM Queue

`.rwf/ci/queue/` on the UMBRELLA branch holds one empty file per submitted
ticket:

| Directory | Contents |
| --- | --- |
| `active/` | Zero or one ticket currently being processed. |
| `queued/` | Tickets ready to be processed. |
| `waiting/` | Tickets whose dependencies are not yet `completed` in the parent. |
| `timed-out/` | Tickets whose conflict or manual-test wait expired. |

Each entry is named:

```text
<issue-key>[=<id>,<id>…][~<field>[=<value>]]…
```

`=` lists the dependencies still incomplete. It appears only in `waiting/` and
is removed when the entry moves to `queued/`. Each `~` field records one thing
about the entry:

| Field | Meaning |
| --- | --- |
| `~stop-on-fail` | The submission asked for testing to stop at the first failure. |
| `~auto-test=<duration>[,<deadline>]` | <p>`<duration>`: an upper bound on how long the outstanding automatic tests take, in `[[h-]m-]s` format (like `manual-test-timeout.txt`'s, with `-` instead of `:`).</p><p>`<deadline>`: present while a run is working on the entry; the time at which the host cuts that run off. Without it, the entry is free for the next `kickstart` to take.</p> |
| `~conflicts[=<deadline>]` | Merging the ticket onto the parent conflicted; its owner has until `<deadline>` to resolve it. Without the deadline, in `timed-out/` only: that wait expired. |
| `~manual-test[=<deadline>]` | The automatic tests passed; the entry waits for manual results until `<deadline>`. Without the deadline, in `timed-out/` only: that wait expired. |

Deadlines are in UTC, as `YYYY-MM-DDTHH-MM-SSZ`, with `-` instead of `:`, which
Windows forbids in file names. `~` cannot appear in a branch name, so it
separates unambiguously; `=` and `,` are legal in file names on every platform.
For example, `issue.786.0=812~stop-on-fail` in `waiting/`, and
`issue.786.0~stop-on-fail~auto-test=30-0,2026-12-01T22-30-00Z` (30 minutes) in
`active/`.

The `<duration>` estimate adds up, over the outstanding automatic tests, the
longest of each test's last recorded `duration:` values (see [Running
Tests](#running-tests)). How many records are considered is set in
`.rwf/ci/duration-sample-window.txt`; absent, empty or invalid means 10. If a
test has no recorded duration, the estimate is the time the current run has
left, less a margin.

Queue changes are file moves and renames committed to the UMBRELLA branch and
pushed with compare-and-swap. A rejected push is re-evaluated against the new
tip, not replayed. A submission that finds dependencies incomplete commits its
`waiting/` entry the same way, from the client, without starting CI.

Only the active ticket is tested, so time isn't spent on candidates whose
results would be invalidated by the next merge. At most one run works on a
parent's queue at a time: a run claims the `active/` entry by writing the
`~auto-test` deadline in a compare-and-swap push, and other runs leave an entry
alone while its deadline hasn't passed. An entry without a deadline (handed
off, see step 4.2 of [`kickstart`](#kickstart)) or with one that has passed
(its run ended without finishing) is taken by the next `kickstart`.

### `kickstart`

```text
rwf umbrella kickstart <parent-key> [--debug]
```

`kickstart` processes the parent's queue. `done --remote` runs it in the same
VM after queuing a ticket; the deferred timeout action runs it after a
conflict or manual-test deadline; and a run that runs short of time starts a
fresh one to take over the active entry (step 4.2). It runs in CI; run
locally it fails unless `--debug` is given, in which case it runs the same
procedure but logs instead of contacting anyone or setting up a timeout. The
"local" branches below are taken by local `done`, which runs step 4 on its own
ticket.

1. If `waiting/` is not empty, move every entry whose dependencies are now
   `completed` in the ticket records (see
   [Where the Records Live](#where-the-records-live)) to `queued/`.
2. If `active/` is not empty:
   1. If the entry has `~conflicts`:
      1. If the ticket's latest PRELIM contains the parent's tip, its owner
         has resolved the conflict: cancel its timeout action with
         `ci cancel <parent-key> <issue-key>`, replace `~conflicts=<deadline>`
         with an `~auto-test` deadline as in step 3, and go to step 4.
      2. Otherwise, if its deadline has passed, move it to `timed-out/`,
         keeping `~conflicts` without its deadline, and go to step 3.
      3. Otherwise, stop.
   2. If the entry has `~manual-test`:
      1. If its manual results are complete, cancel its timeout action with
         `ci cancel <parent-key> <issue-key>` and go to step 4. With
         `~stop-on-fail`, a recorded `failed` counts as complete.
      2. Otherwise, if its deadline has passed, move it to `timed-out/`,
         keeping `~manual-test` without its deadline, and go to step 3.
      3. Otherwise, stop.
   3. Otherwise, if the entry's `~auto-test` has no deadline, or its deadline
      has passed, take the entry over: write a new deadline as in step 3 and
      go to step 4.
   4. Otherwise, another run is working on the entry: stop.
3. If `active/` is empty and `queued/` is not, move a randomly selected entry
   from `queued/` to `active/`, writing its `~auto-test` estimate and, as its
   deadline, the time this run will be cut off (`ci deadline`, see
   [CI Adapter](#ci-adapter)), in the same push.
4. If `active/` is not empty:
   1. If the ticket has no PRELIM, or the parent's tip has moved since its
      latest PRELIM was created, create a new PRELIM (see [Done](#done)). If
      the merge conflicts:
      - Locally, report the conflict and stop.
      - Otherwise, replace the `~auto-test` deadline with
        `~conflicts=<deadline>` (now plus the timeout in
        `.rwf/ci/conflict-resolution-timeout.txt`), contact the ticket's owner
        with `contact`, set up a one-time deferred action with `ci delay
        <parent-key> <issue-key>`, and stop. The owner resolves the conflict on
        the PRELIM and submits `rwf done --remote` again. Holding the entry in
        `active/` means the conflict is resolved once, against a parent that
        doesn't move meanwhile.
   2. Run the outstanding automatic tests (see [Running Tests](#running-tests)).
      In CI, if the `~auto-test` estimate doesn't fit in the time this run has
      left, hand off instead of starting them. While they run, RWF watches that
      time and, shortly before the cut-off, stops the running test, commits and
      pushes the results of the tests that finished, and hands off. To hand off,
      it calculates the estimate for the remaining tests and doubles it, capped
      at the host's longest run (6 hours on GitHub), and removes the deadline,
      in one push; then it starts a fresh `kickstart <parent-key>` with the
      doubled estimate as its time limit using `ci kickstart <parent-key>
      <time-limit>`, and stops. The fresh run claims the entry in step 2.3. If
      all the tests need more than the longest run, several runs share them;
      tests running that long should be investigated to determine if they need
      to be.
   3. If all automatic tests passed and manual tests still need to run:
      - Locally, run the manual tests and stop.
      - Otherwise, replace `~auto-test` with `~manual-test=<deadline>` (now
        plus the manual-test timeout), notify the `tester` accounts with
        `contact` (see [Contact Adapter](#contact-adapter)), set up a one-time
        deferred action with `ci delay <parent-key> <issue-key>`, and stop.
   4. If any test failed (`failed` or `skip-as-failed`):
      - The PRELIM has been tagged by step 4 of
        [Running Tests](#running-tests).
      - Locally, report the failure and stop.
      - Otherwise, contact the author, remove the entry from `active/`, and
        go to step 3.
   5. If all tests passed (`succeeded` or `skip-as-succeeded`), the PRELIM
      has been tagged by step 4 of [Running Tests](#running-tests). Then:
      1. Record the ticket as `completed` with `tickets stop done`, as an
         `RWF-TICKETS: <last-issue-version> (done)` commit (see
         [Where the Records Live](#where-the-records-live)).
      2. Set the version with `version next-parent [<bump-ver>]`.
      3. Merge, keeping Git's default merge message (see
         [Commit Messages](#commit-messages)). On the server this is one
         atomic push of the parent and the `UMBRELLA` branch, and in the
         `continuous` model `rwf/UMBRELLA-main`, which also removes the entry
         from `active/`.
      4. Tag the merge with the new version, adding `-CI-SKIP` if needed.
      5. Locally, stop. Otherwise, go to step 1, since the merge may have
         released `waiting/` entries.
   6. If some tests could not run (`incomplete`, for example a parse or build
      failure):
      - Locally, report the failure and stop.
      - Otherwise, contact the author, remove the entry from `active/`, and
        go to step 3.
5. Otherwise, if `timed-out/` is not empty, move all its entries to
   `queued/`, dropping their `~conflicts` and `~manual-test` fields, and go to
   step 3. Step 4 then redoes whatever is still needed: it merges the parent
   again if the PRELIM is out of date, which may conflict again, and asks for
   the manual tests again if their results are still missing.

The deferred timeout action runs `kickstart <parent-key>` once, after the
entry's deadline. Step 2 goes by the deadline written in the entry, not by
which run arrives, so the action does nothing if the entry has moved on, and a
`kickstart` that arrives after the deadline for another reason acts on it just
the same.

### CMD Branch Cleanup

`.rwf/cmd-clean/` on an UMBRELLA branch holds one empty file per completed
ticket of that umbrella, named after the ticket's last CMD branch: the one
that ran its `done --remote`. `done` deletes the
ticket's other CMD branches and keeps that one so that `rwf remote-status`
can still read its result. The UMBRELLA is responsible for deleting it: before
an UMBRELLA branch is deleted, every branch listed there is deleted. For
`rwf/UMBRELLA-main` and `rwf/UMBRELLA-develop`, which are never deleted, the
same daily scheduled CI job deletes listed CMD branches older than 30 days,
measured from the commit that added the entry, and removes their entries.

## Breaking Down a Ticket

```text
rwf umbrella make
rwf umbrella edit [<ticket-id>]
rwf umbrella view [<ticket-id>]
rwf umbrella list [<ticket-id>] [--depth <depth>]
```

`<ticket-id>` is the umbrella's ticket ID, a ticket number or a placeholder,
and defaults to the current ticket.

`umbrella make` converts the current ticket into an umbrella by creating its
UMBRELLA branch, and breaks it down into child tickets described by a graph
file. It only changes files: it writes the graph file to
`.rwf/umbrellas/<ticket-id>.md`, adds each child to `tickets.csv` and to the
new UMBRELLA branch's `merge-authorise.csv` under its placeholder ID, and
commits. Children are only converted into tickets on the ticket server when
`to-tickets` is asked to (see [Creating the tickets](#creating-the-tickets));
any that never are stay placeholders.

Like `git commit`, it builds the file from two templates:

- If standard input is redirected, for example `rwf umbrella make < graph.md`,
  that input followed by the instructions template is written to
  `.rwf/umbrellas/<ticket-id>.md`. The input file can be kept anywhere outside
  the repository, so no temporary file is added to it. With `--remote`, the
  input travels on the CMD branch as `.rwf/ci/stdin` (see
  [Remote Commands](#remote-commands)).
- Otherwise, the graph template followed by the instructions template is
  written there, with the ticket ID filled in, and opened in Git's configured
  editor (`git var GIT_EDITOR`).

If the file contains only whitespace once HTML comments are removed, it is
deleted and nothing else changes. Otherwise it is verified before the command
returns (see [Creating the tickets](#creating-the-tickets)); a failure is
reported loudly with a specific error message.

`umbrella edit` changes a breakdown file and verifies it again. If standard
input is redirected, that input replaces the file, so an agent can read the
breakdown with `umbrella view`, change it and write it back; otherwise the file
is opened in the editor. Only placeholders that have not been started may be
changed. A placeholder that has been started or completed, that is marked as
being converted (see [Creating the tickets](#creating-the-tickets)), or that
has been converted into a ticket on the server, is locked; an edit that
changes one is rejected, naming it. Changed titles are written to
`tickets.csv`.

`umbrella view`, `umbrella edit` and `umbrella list` find a breakdown file in
`.rwf/umbrellas/` or, while a conversion is pending, in
`.rwf/umbrellas/to-tickets/`.

`umbrella view` prints the breakdown file, in the graph-file format that
`umbrella make` and `umbrella edit` read. Once every placeholder in it has
been converted into a ticket, the file no longer exists, and `umbrella view`
reports that there is no pending breakdown.

`umbrella list` lists the placeholders under the umbrella that have not been
converted into tickets, as nested bullets following the breakdown files: a
placeholder that is itself broken down shows its own placeholders one level
further in. `--depth` limits how many levels are shown; the default is all.

Graph template:

````markdown
<!--
## Graph
```mermaid
graph TD
  A --> <ticket-id>
  B --> <ticket-id>
  A --> B
```

## Node A

### <title>

<description>

## Node B

### <title>

<description>
-->
````

Instructions template:

```markdown
<!-- The DAG must have no cycles and each node must have a path to
     <ticket-id> -->
```

An umbrella is implemented in rounds: the children whose dependencies are
complete are started from the umbrella's current tip, implemented and merged
into the umbrella, and then the next ready children are selected, until the
umbrella is finished.

A child may also be started speculatively, before its dependencies are
complete; `start` warns that it is speculative and lists the incomplete
dependencies (see [Ticket claims](#ticket-claims)). It also starts from the
umbrella's current tip, so it does not yet contain its dependencies' work.

Speculative work is tested against a predefined interface shared with the
dependency, using the executable-interface engine (record, replay and test;
see #518, with the JavaScript implementation from #670). The provider proves
it conforms with `test()` against a recording, and the speculative consumer
runs `replay()` of the same recording in place of the provider. The child
stops short of `done`: `rwf done --remote` puts it in `waiting/` until its
dependencies are `completed`, and `kickstart` then rebuilds its PRELIM on the
umbrella's tip, which now holds the real dependency, so that run is the real
integration test. If it fails, nothing has merged and the ticket stays
`active` for the author to fix.

### Graph File

````markdown
## Graph
```mermaid
graph TD
  A --> 660
  B --> 660
  A --> B
```

## Node A

### <title>

<description>

## Node B

### <title>

<description>
````

- The `## Graph` section is a Mermaid graph whose edges funnel into the ticket
  being broken down. Its node IDs are placeholders, one per new ticket.
- Each node has a `## Node <id>` section. Its `###` heading is the ticket's
  title; the rest is the description.
- The graph is self-contained: it does not refer to existing tickets other
  than the one being broken down.
- Every node is a child of the ticket being broken down: it branches from, and
  merges into, that ticket's branch. Edges between nodes are ordinary
  dependencies that only control order.
- Any child can later be broken down into its own umbrella with
  `rwf umbrella make` on that child. The original graph does not show this.

### Placeholders

Placeholder IDs are qualified by the ticket being broken down and use
spreadsheet-style uppercase names at each level, separated by dots: `660.A`,
`660.B`, … `660.Z`, `660.AA`, and so on. A ticket broken down while it still
has a placeholder ID nests another level, e.g. `660.A.B`. Uppercase only
avoids branch-name collisions on case-insensitive filesystems.

Placeholder rows are added to `tickets.csv` so work can continue offline, and
a placeholder ticket may be started, claimed, tested and merged like any other.

A placeholder need never become a ticket on the server. Breaking work down is
often an engineering step, splitting a problem into tasks small enough that an
agent stays within each one's scope, rather than something the ticket server
needs to show; and writes to the server are limited. So only the larger pieces
are converted into tickets, and the rest stay permanent placeholders, tracked
in the repository. In a car, the engine and the injector assembly would get
tickets, while the hose connecting them is still tracked but needs no ticket of
its own. `to-tickets --depth` chooses how far down conversion goes (see
[Ticket synchronization](#ticket-synchronization)).

When a placeholder is replaced by a real ticket ID, every placeholder below it
is renamed too, with the new ticket number in place of the converted part: when
`660.A.B` becomes 812, `660.A.B.C` becomes `812.C` and `660.A.B.C.D` becomes
`812.C.D`. Its breakdown file `.rwf/umbrellas/660.A.B.md` becomes `812.md`. For
the converted placeholder and for each renamed one:

- Every reference to it in `tickets.csv` and in the umbrella's
  `merge-authorise.csv` is replaced.
- If the ticket was already started under its placeholder, its `alias` column
  records the placeholder, because its branch's identity commit still names the
  placeholder. Parent lookup and the `tickets.csv` merge driver match on
  `alias`. A ticket created on the tracker before it was started has a blank
  `alias`. If the ticket is renamed again later, for example `660.A.B.C` to
  `812.C` and then to 915, `alias` keeps the first placeholder, since that is
  what the immutable identity commit names.
- Its branches (issue, PRELIM and UMBRELLA) are renamed, since their names
  contain the placeholder. The rename works as for a title change (see
  [Branch Names](#branch-names)).

### Creating the Tickets

`umbrella make` and `umbrella edit` verify the whole file: the graph has no
cycles, every node has a path to the ticket being broken down, every node has
a section with a title, and no node refers to an existing ticket other than
the one being broken down.

Placeholders are converted into tickets by `to-tickets`, to the depth it is
given (see [Ticket synchronization](#ticket-synchronization)):

1. In each affected breakdown file, mark the heading of every placeholder being
   converted as `## Node <id> - converting to ticket`, move the file from
   `.rwf/umbrellas/` to `.rwf/umbrellas/to-tickets/`, and commit it as
   `RWF-TICKETS: <last-issue-version> (preconvert)`, before any ticket is
   created.
2. Create the tickets in bulk through `.rwf/repo/tracker`. For each node:
   - Created: replace its placeholder with the ticket ID in the file, in
     `tickets.csv` and in the umbrella's `merge-authorise.csv`, and remove the
     mark.
   - Rejected, for example "submitted too quickly": no ticket was made, so the
     node is left as it is and is tried again later.
   - Outcome unknown, for example a request that timed out without a response:
     change the mark to `## Node <id> - ticket creation attempted`. On a retry,
     such a node is first looked up on the server by its exact title and only
     created if it is not found.
3. Synchronize the dependency links between the umbrella's tickets on the
   server and write the breakdown notes (see [Breakdown note](#breakdown-note)).
   Then, for each file in `.rwf/umbrellas/to-tickets/`:
   - no placeholders left: delete it;
   - placeholders left, none of them marked: move it back to
     `.rwf/umbrellas/`;
   - any node still marked: leave it there.

   Commit the changed records and breakdown files as
   `RWF-TICKETS: <last-issue-version> (convert)`: one commit in the `develop`
   model; in the `continuous` model, the records on `rwf/UMBRELLA-main` first
   and the breakdown files on the umbrella's branch second (see
   [Where the Records Live](#where-the-records-live)).

A file left in `.rwf/umbrellas/to-tickets/` has a conversion still pending,
for example because the tracker was unreachable or a limit was reached. A
later `to-tickets` or `done --remote` finishes it, converting only its marked
nodes.

### Breakdown Note

Each umbrella's breakdown note is written to the description of its nearest
ancestor that is a ticket on the server: the umbrella itself if it is a
ticket, otherwise the first ticket above it. The breakdown of `660.A.B` is in
660's description, alongside 660's own breakdown and that of `660.A`. When a
placeholder umbrella is converted into a ticket, its note moves to the new
ticket's description.

The notes are the last part of the description, not comments, in tree order,
the ticket's own breakdown first: 660, then `660.A`, then `660.A.B`. Each note
runs from its `## Breakdown of …` heading to the next such heading or the end
of the description. A conversion replaces only the note of the umbrella that
changed, so each note always shows the current breakdown. A note contains, in
order:

1. The heading `## Breakdown of #<ticket-id>` for a ticket, which links to it,
   or `## Breakdown of <ticket-id>` for a placeholder.
2. The full Mermaid graph, tickets and placeholders alike, with each node
   labelled `<ticket-id> - <title>`, the title truncated to about 10–15
   characters at a word boundary and ending with `...` when shortened. Where
   the tracker renders Mermaid links and tooltips, each ticket's node links to
   it and shows the full title on hover.
3. A section for each child. For a ticket on the server, only the heading
   `### #<ticket-id> - <title>`, which links to the ticket and its description.
   For a placeholder, the heading `### <ticket-id> - <title>` followed by its
   description, since it has nothing to link to.

The note is written in GitHub-flavoured Markdown, where `#<number>` links to
the ticket even inside a heading (see
[Ticket Links in Headings](Workflow_in_a_Nutshell_-_preliminary_feature_testing.md#github-ticket-links-in-headings)).
For any other tracker, `.rwf/repo/tracker` converts it to that tracker's
format.

## Pushing and Pulling

```text
rwf push
rwf pull
rwf fetch
```

Nothing is pushed unless told to, so RWF commands work without a connection.
These commands exchange RWF's state with the server, which plain Git commands
would miss or handle without RWF's protection:

- `rwf push` pushes the current branch, its parent, the `rwf/UMBRELLA-` branch of
  each, their `v<version>…` tags, and the deletion of the server names of
  retired PRELIM branches (see [Branch Names](#branch-names)). In the
  `continuous` model it also pushes `rwf/UMBRELLA-main`, which holds the ticket
  records. It never pushes `PAUSE-` or `ABORT-` branches; only
  `pause --push` and `abort --push` do (see [Pausing a Ticket](#pausing-a-ticket)).
  Commits that belong together, such as a landing with its `done` record, or
  an `add` or `convert` whose records and breakdown files are on different
  branches, are pushed in one `git push --atomic`. Unrelated branches are
  pushed separately, so that one rejected branch does not hold back the
  others.
- `rwf fetch` fetches the same branches and tags.
- `rwf pull` updates the current branch and its parent, and in the
  `continuous` model `rwf/UMBRELLA-main`, from the server, after checking the
  merge drivers (see [Merge drivers](#merge-drivers)). A plain `git pull` is
  not protected by that check.

## Remote Commands

Only `--remote` commands ever trigger execution. An ordinary push never does.
The exceptions are [`kickstart`](#kickstart)'s deferred timeout action and its
hand-off to a fresh run, which run `rwf umbrella kickstart` directly rather
than through `.rwf/ci/rwf`.

A remote command is the local command wrapped. On the CI VM, the wrapper:

1. Checks and, if needed, registers RWF's Git merge drivers in the VM's
   clone (see [Merge drivers](#merge-drivers)).
2. Runs the same command on the source branch. If the CMD branch has a
   `.rwf/ci/stdin` file, the command's standard input is redirected from it
   (`rwf <command> < .rwf/ci/stdin`); otherwise nothing is redirected. A client
   that works only through the Git host writes `.rwf/ci/stdin` in the same
   commit as `.rwf/ci/rwf`, and `rwf … --remote` does it with the command's own
   standard input. The file exists only on the CMD branch, never on the source
   branch, so it is removed with the CMD branch (see [CMD Branch
   Cleanup](#cmd-branch-cleanup)).
3. Adds and commits the command's changes on the source branch, and pushes.
   If the push is rejected because the branch has moved on, it pulls, which
   merges the new tip into its commit using the merge drivers, and pushes
   again, repeating until the push succeeds. It never rebases: rebasing would
   rewrite commits that test evidence and version tags refer to. If that merge
   reports a real conflict, it does not push: it records the conflict in the
   command's standard error and contacts the author.
4. Writes the command's standard output, standard error and exit code to
   `.rwf/ci/stdout`, `.rwf/ci/stderr` and `.rwf/ci/exit-code`, and adds,
   commits and pushes them on the CMD branch in one commit and one push.
   `done --remote` is the only command that behaves differently (see
   [Remote done](#remote-done)).

Remote-capable commands can take `--remote [--poll [<interval> ...]]` which
updates the `.rwf/ci/rwf` file, which triggers a CI action.  The `.rwf/ci/rwf`
file contains the parameters to `rwf` and adds a `n` item to the `--remote`
switch.  E.g. `rwf <some-command> --remote [--poll [<interval> ...]]` will
result in `.rwf/ci/rwf` containing `<some-command> --remote n`, where `n` is the
retry number starting at `0`. `--poll` is client-side and is not recorded.

`--poll` checks immediately and then waits between status checks. Each
interval uses the `[[h:]m:]s` format (see [Manual Tests](#manual-tests)).
Supplied intervals are successive delays: `--poll 5 15 1:00` waits 5 seconds,
then 15, then repeats 1-minute delays until completion. With no intervals,
`--poll` uses 15-second delays. Without `--poll`, submission returns without waiting.
These delays are separate from the manual-test timeout.

The status of a previously submitted command is read without resubmitting it:

```text
rwf remote-status [<cmd-number>] [--poll [<interval> ...]]
```

Without `<cmd-number>`, it reports the most recent command.

`start`, `pause`, `resume`, `reclaim`, `abort` and `done` all accept
`--remote`, because a worker operating only through the Git host, such as
ChatGPT, has no other way to change a ticket's state. Run remotely, they act
on the branch as pushed: a remote `pause` or `abort` creates its `PAUSE-` or
`ABORT-` branch with nothing stored, since any work has already been pushed,
and a remote `resume` or
`reclaim` records the new start without switching any checkout. Only a local
`pause` appends to `last-paused.txt`.

`parent`, `fix`, and shell activation are local-only.
They reject `--remote` with an explanation that the operation acts on the
caller's local checkout or shell. Their help and tab completion do not offer
`--remote` or its dependent polling options. The commands remain available locally.

All remote commands are put in a CMD branch off the tip of the branch to
execute from (the source branch). The CMD branch is named
`CMD-<cmd-number>-<source-key>`, using the source branch's stable key. The CI enters from the CMD branch, reads
the command from `.rwf/ci/rwf`, switches to the CMD branch's parent (the
source branch) and executes the command there. The execution may mutate the
source branch, for example by committing test results, which is why the CMD
branch MUST be rooted at the tip of the source branch. The command's output
and result are stored in `.rwf/ci/stdout`, `.rwf/ci/stderr` and
`.rwf/ci/exit-code` in that CMD branch.

The CMD commit's message is the source key alone. The CI job takes its
concurrency group, `rwf-cmd-<source-key>`, from that message (on GitHub,
`github.event.head_commit.message`), since a group must be named before the
job's VM starts and can't be cut out of the branch name.

`--remote` rejects a submission while an earlier CMD branch for the same
source key has no `.rwf/ci/exit-code` yet, since that command may still
move the source branch's tip. Re-pushing the same CMD branch to retry a run
that was never queued is not a new submission.

## Testing

Tests are declared in two catalogues: permanent tests in `.rwf/ci/tests.json`
and replay tests in `.rwf/ci/tests-replay.json`. A test's kind is in its name,
so the catalogues don't record it:

| Kind | Name | Catalogue |
| --- | --- | --- |
| Automatic | `issue.<ticket-id>--<description>` | `tests.json` |
| Manual | `issue.<ticket-id>-manual--<description>` | `tests.json` |
| Replay | `issue.<ticket-id>-replay--<description>` | `tests-replay.json` |

Permanent tests show that a ticket does what it claims and protect it once
merged: every permanent test in a branch's catalogue keeps running on later
PRELIMs. A ticket that isn't an umbrella has exactly one permanent test,
automatic or manual. Needing several is a reason to revisit the ticket's
breakdown; combining independent tests inside one to disguise that need is not
acceptable. An umbrella has one or more permanent tests, and they check only
how its children work together, for example different combinations of them. A
child's own behaviour belongs in that child's test, and behaviour that is
neither a child's nor the children's working together means the breakdown is
missing a child.

Automatic tests are written against interfaces, not platforms, so one test
runs everywhere. An operation a platform doesn't support is part of the
interface's behaviour, which the test checks, so an automatic test never skips
itself.

Tests may run individually or in groups, locally or through supported remote
commands. Applicable results already recorded for the same source, test inputs
and environment can be reused. Required tests without applicable passing
results remain outstanding and are run during completion, including on the
server when deferred. An applicable failure prevents merge.

By default all selected tests are run, regardless of failures. Add
`--stop-on-fail` to stop at the first failure, e.g.
`rwf test all --stop-on-fail`.
`done` and `kickstart` forward it to testing.

Every test gets an explicit result:

| Result | Meaning |
| --- | --- |
| `succeeded` | Ran and passed. |
| `failed` | Ran and failed. |
| `skip-as-succeeded` | Not run, and treated as passed, as reported by a manual tester. |
| `skip-as-failed` | Not run, and treated as failed, as reported by a manual tester. Tests not run because of `--stop-on-fail` also get this result. |
| `incomplete` | Could not run, for example because of a parse, build or infrastructure failure. Recorded only by runs on the server, which write a result file for it like any other result; a local run reports it and records nothing. |

Not having run is evidence, so a skipped test is recorded, never omitted. The
newest result for each test decides, so a test recorded as `skip-as-failed`
runs again on the next attempt. How results decide the outcome and its tag is
under [Done](#done).

Each test's result is written to its own file,
`.rwf/ci/test-results/<id-range>/<test-id>.md`, replacing any earlier result for
the same code; earlier results stay in Git history (`git log -p` on the file).
The file's first line is the title `# Testing <test-name> on
issue.<ticket-id>.<Q>.<R>.<S>[-<addendum>]`, naming the test, the
implementation that ran it and the version it tested. It then records, one `field: value` per line, only what Git cannot
supply:

| Field | Contents |
| --- | --- |
| `result:` | `succeeded`, `failed`, `skip-as-succeeded` or `skip-as-failed`; or `incomplete`, from runs on the server only. |
| `tester:` | The [claimant](#claimant) who ran the test, which may differ from the commit's author. |
| `machine:` | The `--machine <info>` given, or the host name. |
| `environment:` | The OS, OS version and architecture, detected automatically. |
| `runner:` | `local`, or CI with a link to the run, where its full log is kept. |
| `duration:` | How long the test took, in `[[h:]m:]s` format. `kickstart` estimates run times from it (see [PRELIM Queue](#prelim-queue)). |
| `reason:` | Only for `failed` and `skip-as-…` results: a short failure message, or the test after which `--stop-on-fail` skipped it. |

The tested code is given by the commit that added the file, and the time by
the commit time. Full logs are not kept in the repository. Remaining tests and
outcomes are determined from the catalogues and these files, without a
separate pending-results file. AIs are trusted for now. `.rwf/ci/testers.txt`
describes accepted testers when that policy is applied; ticket ownership and
test-result attribution remain distinct.

### The `rwf test` Command

```text
rwf test [--automatic|--manual|--replay] [--stop-on-fail] [--count] [all | children | family | <test-id>...]
```

What to run:

- No test IDs: the current issue's tests.
- `children`: the tests of every descendant merged into the branch so far.
  Descendants not yet merged are unknown to the branch.
- `family`: `children` plus the current issue's tests.
- `all`: every test in the branch's catalogues. Nothing else runs them all,
  so a full run is never started by accident.
- `<test-id>...`: those tests.

`--automatic`, `--manual` and `--replay` restrict the run to one kind; a
selected test of another kind isn't run, and is reported as skipped. `--count`
prints how many tests would run instead of running them. Automatic and replay
tests run before manual ones.

Each test's status is written to standard error, one line per test:

```text
<test-id>: <status>
```

where `<status>` is `Success`, `Skipped as succeeded`, `Skipped as failed`,
`Fail`, `Incomplete`, `Nonexistent` (no such test, or the current issue has
none), or `Automatic skipped`, `Manual skipped` or `Replay skipped` (not of
the kind asked for). The exit code is the highest that applies:

| Exit code | Meaning |
| --- | --- |
| 0 | Success: every test `succeeded` or `skip-as-succeeded`, or nothing of the kind asked for exists. |
| 1–19 | RWF errors: 1 for a general error, 2 for bad arguments; the rest are reserved. |
| 20 | Some test `skip-as-failed`. |
| 21 | Some test `failed`. |
| 22 | Some test `incomplete`. |

The order of 20–22 is the outcome order under [Done](#done), so a run's exit
code also gives its outcome. Partial passing runs can collectively satisfy
coverage when their evidence remains applicable.

### RED/GREEN

`rwf test RED` and `rwf test GREEN` run the current issue's tests: RED
expects them to fail, GREEN to pass. They take no test name, and report an RWF
error if the issue has no tests. The optional development sequence is:

1. Write and register the issue's tests for the intended behaviour.
2. Run `rwf test RED` before the implementation. Confirm the expected failure,
   rather than a runner error.
3. Implement the change.
4. Run `rwf test GREEN`. Fix the implementation until the tests pass.

Skipping RED/GREEN does not exempt any required test from final validation.

### Replay Tests

[Replay](REPLAY.md) specifies black-box API contract verification and playback.
This section defines how RWF manages replay tests.

A replay test stands in for a test that doesn't exist yet: for speculative
verification, for pinning behaviour before a refactor or a migration, and
similar uses. A ticket may have any number, in addition to its permanent test.
They're registered in `.rwf/ci/tests-replay.json`, and their files live in
`.rwf/ci/tests-replay/`; permanent tests' sources stay wherever the
repository's test harness expects them, and never go in `tests-replay/`.

`done` runs the current ticket's replay tests if they have not already passed.
A replay test is deleted by the ticket that adds the test replacing it, in the
same change, so it is never removed before its replacement exists. Git history
keeps it.

### Manual Tests

Manual tests run like this:

```
<user> <system> <repo-dir> RWF (issue.<ticket-id>.<round>[-<addendum>]--<title>)
$ rwf test --manual [all | children | family | <test-id>...]

  # On running a manual test, will wait for completion.
  # A is the current number of manual tests already reported.
  # B is the total number of manual tests to be done.

<user> <system> <repo-dir> RWF manual A/B (issue.<ticket-id>.<round>[-<addendum>]--<title>)
$ rwf test (succeeded|failed|skip-as-succeeded|skip-as-failed)
```

Manual tests are named `issue.<ticket-id>-manual--<description>` (see
[Testing](#testing)). A manual test declares a command that RWF runs,
typically bringing up a GUI; RWF waits for it to finish and returns to the
prompt, where the tester reports the outcome, or skips the test with one of
the `skip-as-…` results.

The tester and machine are recorded with each manual result:

```text
rwf test --manual [--tester <claimant>] [--machine <info>]
```

`<claimant>` is defined under [Claimant](#claimant). It defaults to the
claimant running the command.

Remote `done` completes all required automatic tests before notifying the
`tester` accounts (see [Contact Adapter](#contact-adapter)), and only requests
manual tests once they have all passed. The queue's
active ticket waits for manual results for the duration configured in
`.rwf/ci/manual-test-timeout.txt`, using `[[h:]m:]s`: `1:00:00` is one hour and
`1:02:30` is 1 hour 2 minutes 30 seconds. Fields aren't limited to their usual
range, so `3600`, `0:60:0`, `0:59:60` and `1:0:0` all mean one hour. On expiry, the entry moves to
`timed-out/` so other submissions progress. It stays unmerged until its
required manual results pass; timeout is not test failure.

The minimum timeout is one hour, so that testers aren't sent repeated requests
and idle VMs aren't started in quick succession. A value below one hour is
invalid. If the timeout file is absent, empty or invalid, RWF warns that the
timeout is not specified or is invalid and uses the minimum of one hour. For
local execution outside CI, `done` returns to the `manual A/B` shell prompt so the
tester can perform and report the manual tests.

## Pausing a Ticket

This is like `git stash`, but the work is stored on an ordinary branch, so once
that branch is pushed it can be resumed from another clone or by another
worker, and the ticket's state changes.

Nothing is pushed unless the user explicitly pushes it, so `pause`, `abort`,
`resume` and `reclaim` work locally without a connection. A remote `pause` or
`abort` reaches the server because the remote-command wrapper pushes what it
ran (see [Remote Commands](#remote-commands)).

`pause --push` and `abort --push` also push the `PAUSE-` or `ABORT-` branch. If
the ticket is already paused or aborted, they push the existing branch without
storing anything again, so a stop made offline can be published later.

```
<user> <system> <repo-dir> RWF (issue.<ticket-id>.<round>[-<addendum>]--<title>)
$ rwf pause [<store>]

<user> <system> <repo-dir> RWF (issue.<ticket-id>.<round>[-<addendum>]--<title>)
$ rwf parent

<user> <system> <repo-dir> RWF (parent-branch)
$ # do what needs to be done

<user> <system> <repo-dir> RWF (parent-branch)
$ rwf resume [<ticket-id> [<addendum>]] [--claimant <claimant>]

<user> <system> <repo-dir> RWF (issue.<ticket-id>.<round>[-<addendum>]--<title>)
$ # back to where you were.
```

### Storing the Work

`pause` and `abort` never commit the work itself to the issue branch. They
first record the stop in the ticket's `claim-history` (see
[Where the Records Live](#where-the-records-live)): on the issue branch in
the `develop` model, or on `rwf/UMBRELLA-main` in the `continuous` model. The
issue branch's tip is then `B`. Then they create a separate branch at `B`,
`PAUSE-<issue-key>` or `ABORT-<issue-key>`, holding the work. The branch is
always created, even when
nothing is stored, so its existence is the record that the ticket was paused
or aborted. It holds up to two commits:

| Commit | Message | Holds |
| --- | --- | --- |
| First, on `B` | `RWF-STAGED` | The staged changes. |
| Second, on the first or on `B` | `RWF-UNSTAGED` | The selected unstaged changes, untracked files and ignored files. |

Either commit is left out when it would be empty. A branch with no commits has
nothing to recover.

`<store>` selects what is stored, mapping to the `git stash` switches for
those used to them:

| Switch | Stores | `git stash` equivalent |
| --- | --- | --- |
| *(none)* | `--staged --modified` | `git stash` |
| `--staged` | Staged changes. | `--staged` |
| `--modified` | Unstaged changes to tracked files. | |
| `--untracked [<file>...]` | Untracked files: all of them, or only those named. | `-u` with a pathspec |
| `--all` | Everything, including ignored files. | `-a` / `--all` |
| `-u`, `--include-untracked` | `--staged --modified --untracked` | `-u` / `--include-untracked` |
| `-a` | `--all` | `-a` |

Changes that are not selected are left as `git stash` leaves them.

`--all` stores ignored files, which are often build output or local secrets
such as `.env` files. Unlike a stash, the `PAUSE-` or `ABORT-` branch is meant
to be pushed, and pushing it publishes them. So `--all` lists the ignored files
it would store and stops, telling the user to repeat the command with
`--do-it-anyway` to proceed. It also says that `git stash` is an alternative
that is never published, but that it does not change the ticket's state.

`pause` stays on the issue branch; use `rwf parent` to switch away. After a
successful local pause, the arguments for resuming it are appended to
`<worktree-git-dir>/rwf/last-paused.txt`.

### Restoring the Work

`resume` and `reclaim` check out the issue branch, still at `B`, and restore
the stored work exactly as it was:

- The working tree gets the files of the stop branch's tip commit.
- The index gets the tree of the `RWF-STAGED` commit, or `B`'s tree if there
  is none.
- HEAD stays at `B`.

Staged changes therefore come back staged, unstaged changes unstaged, and
untracked files untracked. The `PAUSE-` or `ABORT-` branch is then deleted
locally, and the new start is recorded in the ticket's `claim-history`, in the
same place as the stop. A branch that is never resumed or reclaimed stays, as the record
of the stored work. Resuming or reclaiming from another clone requires the
branch to have been pushed.

If the stop branch was pushed, its server copy remains until it is deleted
there. `resume --push` and `reclaim --push` push the issue branch and delete
the server's stop branch together, in one atomic push. If the ticket has
already been resumed or reclaimed locally, they do only that push. Until then,
a stale server copy is harmless: it is ignored once the ticket's
`claim-history` records a newer `resume` or `reclaim`.

If the issue branch has moved since the pause despite the hook below, the
stored changes are applied onto its new tip with a three-way merge, as
`git stash apply` does, and any conflicts are reported.

Without arguments, `resume` resumes the last entry in `last-paused.txt`.
`resume` fails if there is no branch to resume, and requires the resuming
claimant to match the last claimant; a different claimant uses `rwf reclaim`
(see [Ticket commands](#ticket-commands)).

### Guarding a Stopped Ticket

While a `PAUSE-` or `ABORT-` branch exists, the issue branch must not move, or
the stored work would no longer apply cleanly. RWF installs a Git
`reference-transaction` hook, which Git runs before any branch is updated, by
a commit, merge, cherry-pick, rebase, reset or pull. The hook rejects any
update to the issue branch while its `PAUSE-<issue-key>` or
`ABORT-<issue-key>` exists, before anything changes, and tells the user to run
`rwf resume`. It ignores every other update, including fetches. It also ignores
a stop branch, local or fetched from the server, when the ticket's
`claim-history` (at the issue branch's tip in the `develop` model, on
`rwf/UMBRELLA-main` in the `continuous` model) records a `resume` or
`reclaim` newer than that stop,
so a server copy left behind after a resume does not block anyone.

Like the merge drivers, a hook is never taken from the repository, so RWF
installs it in each clone, on `rwf init`, `pause` and `abort`. RWF owns a
clearly marked block within the hook file and only replaces that block, leaving
anything else in the file untouched; if the existing hook cannot take such a
block, RWF refuses with an explanation rather than overwrite it. The hook can
be bypassed, and it does not apply to commits made through the Git host's own
interface; RWF's commands check for the stop branches themselves.

`start` fails if the branch already exists; use `resume` instead, or
`start --reopen` for a completed ticket.

## Tests and Versioning

Tests can run individually or as a group. An issue branch's test version is
`vX.Y.Z-issue.P.Q.R.S`, where `X.Y.Z` is the stable version, inherited from the
parent, `P` is the ticket ID and:

| Counter | Counts | Incremented | Reset |
| --- | --- | --- | --- |
| `Q` | The round: the times the ticket was completed before it | By `start --reopen` | Never |
| `R` | Revisions of the implementation after the round's first tested one; test code counts as code | Before testing a changed implementation | To 0 at a round's first version |
| `S` | Reintegrations of that implementation onto a moved parent | Before testing against a newer parent | To 0 at a round's first version, and when `R` is incremented; to 1 when `R` is incremented by a PRELIM merge that needed conflict resolution |

A branch's version is what `version current` prints (see
[Version commands](#version-commands)). On an untested issue branch it is
`X.Y.Z-issue.P.Q.-1.0`, and the first test increments `R` to 0. `X.Y.Z` always
comes from `version.txt`, which the branch's files inherit from its parent: it
stays the same under an umbrella and under `develop`, and changes under `main`
when `main` has moved. `develop` itself has the version
`X.Y.Z-develop.0.R.0` (see [The `develop` Branch](#the-develop-branch)).

When each counter changes is decided by `version for-test` (see step 1 of
[Running Tests](#running-tests)).

These are the issue branch's own test versions, set when tests start and
tagged when they finish. Every successful test run is tagged, on the issue
branch as well as on a PRELIM.

Merging sets one further version, once, when it has been decided that this is
what merges: step 4.5.2 of [`kickstart`](#kickstart) runs
`version next-parent [<bump-ver>]`. Merging into an umbrella or `develop`
takes the parent's version and increments it (R+1, S=0); merging into `main`,
which only happens in the `continuous` model, increments the stable version
according to the ticket's `bump-ver`. Each child would
otherwise set the shared version to its own issue number, either relabelling
the umbrella or conflicting with other children. The tests that ran before it
remain valid, because version preparation only changes version data.

The test results are committed in the repo under
`.rwf/ci/test-results/<id-range>/<test-id>.md`, one file per test (see
[Testing](#testing)). The `<id-range>`, taken from the ticket number in the
test's ID, is to prevent overfilling a directory with files causing performance
issues and/or failures. Each range spans 1,000 ticket numbers: `0-999`,
`1000-1999`, and so on. For example, a test `issue.109-<name>` uses
`0-999/issue.109-<name>.md`.

Tags follow the outcome table under [Done](#done) and are created when testing
ends: `v<version>-CI-FAIL`, `v<version>-CI-SKIP-FAIL`, `v<version>-CI-SKIP` or
`v<version>`. A successful merge is also tagged, with the parent's new version
(see step 4.5 of [`kickstart`](#kickstart)).
Version preparation changes version data through `RepoWorkflow/version`; it must
not change implementation code. Recording completion and creating the tag do
not require repeating tests for the unchanged implementation.

### Version Commands

`RepoWorkflow/version` owns the version. `.rwf/version.txt` holds it, one line,
and is definitive. Every command that changes the version writes
`.rwf/version.txt`, runs `.rwf/repo/version-update`, which copies it into the
repository's own files as appropriate, and commits the change as its own
`RWF-VERSION` commit, whose message says which command made it (see
[Commit Messages](#commit-messages)). `version-update` never commits.

| Command | Does |
| --- | --- |
| `version current` | Prints the current branch's version. See the steps below the table. |
| `version align` | Names the new PRELIM and aligns the version with the parent's before the PRELIM merge. See the steps under [Done](#done). One `RWF-VERSION: umbrella align (from <last-issue-version>)` commit. |
| `version for-test` | Prepares the ticket's version for a test. See step 1 of [Running Tests](#running-tests). One `RWF-VERSION: issue next (from <last-issue-version>)` commit. |
| `version next-parent [<bump-ver>]` | Copies `version.txt` from the parent's tip, then increments it once: by `<bump-ver>` when the parent is `main`, otherwise `R+1, S=0`, reading the umbrella's or `develop`'s version as `version current` does. One `RWF-VERSION: umbrella next (<last-issue-version> into <last-umbrella-version>)` commit. |

`version current` does the following:

1. Take `P` and `Q` from the branch name; on `develop`, `P` is `develop` and
   `Q` is 0. On a branch without them, such as `main`, print `version.txt` as
   is and stop.
2. If `version.txt` contains `issue.<P>.<Q>.` (on `develop`,
   `develop.0.`), take `X.Y.Z`, `R` and `S` from `version.txt`.
3. Else:
   1. Take `X.Y.Z` from `version.txt`.
   2. If on a PRELIM branch, take `R` and `S` from the branch name.
   3. Else, on an issue branch or `develop`, use `R=-1, S=0`: the code on that
      branch has not been tested yet, or nothing has landed on `develop` since
      the last publish.
4. Print `X.Y.Z-issue.P.Q.R.S`, or `X.Y.Z-develop.0.R.0` on `develop`. The
   `-1` is never written to `version.txt`.

### Running Tests

1. Execute `version for-test`:
   1. Take `X.Y.Z`, `P`, `Q`, `R` and `S` from `version current` (see
      [Version commands](#version-commands)).
   2. A PRELIM merge that needed conflict resolution
      (`git merge-tree --write-tree <merge>^1 <merge>^2` reports a conflict;
      see [preliminary feature testing](Workflow_in_a_Nutshell_-_preliminary_feature_testing.md#git-recomputing-a-merges-conflicts-with-merge-tree))
      gets `R+=1, S=1`. Otherwise, a changed or untested implementation gets
      `R+=1, S=0`. For a previously tested, unchanged implementation on a moved
      parent, keep `R` and add 1 to the starting `S`. An unchanged retry on the
      same parent, including after `incomplete`, keeps both counters. A code
      change is any commit other than an `RWF-BRANCH`, `RWF-VERSION`,
      `RWF-EVIDENCE` or `RWF-TICKETS` commit, or the PRELIM's merge with the
      parent. So a revision without an `R.0` version had a conflict that had
      to be resolved.
   3. Write the resulting version to `version.txt` and execute `version-update`.
      If the version changed, also delete all of `.rwf/ci/test-results/`:
      earlier results don't apply to the new version.
   4. Commit with the message
      `RWF-VERSION: issue next (from <last-issue-version>)`, where
      `<last-issue-version>` is the version from step 1.1, with the branch's
      addendum (see [Commit Messages](#commit-messages)), unless no change is
      detected.
2. Run the requested tests.
3. Write each test's result to its own file (see [Testing](#testing)), and
   commit with the message `RWF-EVIDENCE: <last-issue-version>[ <outcome>]`,
   where `<last-issue-version>` is the version just tested, with the branch's
   addendum (see [Commit Messages](#commit-messages)), and `<outcome>` is the run's outcome from the outcome table under
   [Done](#done): `FAIL`, `SKIP-FAIL`, `SKIP-SUCCEED` or `INCOMPLETE`, and
   nothing when every test succeeded. An unchanged rerun whose result files
   come out identical adds no commit.
4. When all of the run's tests, manual ones included, have results, tag the
   version according to the outcome table under [Done](#done). An
   `incomplete` run gets no tag. This is the only place a PRELIM is tagged.

That way, the ticket's version in `version.txt` isn't updated unless a test is
actually run.

### Merging to Parent

This is step 4.5 of [`kickstart`](#kickstart), focused on the merge.

1. Run the tests (see [Running Tests](#running-tests)).
2. If they all passed, then:
   1. Record the ticket as `completed`.
   2. Set the version to the parent's incremented version with
      `version next-parent [<bump-ver>]`.
   3. Merge into the parent.
   4. Tag the merge with the new version, adding `-CI-SKIP` if needed.

## Commit Messages

RWF makes its own commits only for its own state, never for code, and each is
a separate commit whose message starts with an `RWF-` key in capitals. The
keys and their formats:

| Message | Made by | On |
| --- | --- | --- |
| `RWF-BRANCH: <key> RWF-PARENT: <parent-key> (<parent's version>)` | `start`: the empty identity commit (see [Parent Identity](#parent-identity)); `rwf init repo --flow develop` for `develop` | The new branch, as its first commit |
| `RWF-TICKETS: <last-issue-version> (<ticket-op>)`, or `RWF-TICKETS: <last-umbrella-version> (<ticket-op>)` for a `start` or `reopen` | Every change to the ticket records (see [Where the Records Live](#where-the-records-live)) | Where the records live |
| `RWF-VERSION: umbrella align (from <last-issue-version>)` | `version align` (see [Done](#done)) | The issue branch or PRELIM being aligned |
| `RWF-VERSION: issue next (from <last-issue-version>)` | `version for-test` (see [Running Tests](#running-tests)) | The branch being tested |
| `RWF-VERSION: umbrella next (<last-issue-version> into <last-umbrella-version>)` | `version next-parent` (see [`kickstart`](#kickstart)), and `rwf publish` (see [Publishing](#publishing)) | The PRELIM about to land; `develop` for a publish |
| `RWF-EVIDENCE: <last-issue-version>[ <outcome>]` | Running tests (see [Running Tests](#running-tests)) | The branch tested |
| `RWF-STAGED`, `RWF-UNSTAGED` | `pause` and `abort` (see [Storing the Work](#storing-the-work)) | The `PAUSE-` or `ABORT-` branch |

- `<last-issue-version>` and `<last-umbrella-version>` are what
  `version current` printed on that branch before the commit, written without
  `X.Y.Z` and always followed by the branch's `[-<addendum>]`, so every message
  names the implementation it belongs to: `issue.<P>.<Q>.<R>.<S>[-<addendum>]`
  for an issue or PRELIM branch (for example `issue.9.0.2.1`, or
  `issue.9.0.2.1-alt` for a replacement implementation), `develop.0.<R>.0` for
  `develop`, and `X.Y.Z` for `main`. `<last-issue-version>` is the version of
  the ticket's own branch; `<last-umbrella-version>` is the parent's. For an
  `RWF-EVIDENCE` commit, `version for-test` has already set the version, so
  `<last-issue-version>` is the version just tested. A version message does
  not show the version it sets; that is in the commit's change.
- `<outcome>` is `FAIL`, `SKIP-FAIL`, `SKIP-SUCCEED` or `INCOMPLETE`, and is
  left out when every test succeeded.
- `<ticket-op>` in `RWF-TICKETS` names the change: `start <issue-key>`,
  `reopen <issue-key>`, `resume`, `reclaim`, `pause`, `abort`, `done`, `add`,
  `preconvert`, `convert`, `update` or `migrate`, for example
  `RWF-TICKETS: issue.5.0.-1.0 (start issue.9.0)`. `add`, `preconvert` and
  `convert` also cover the breakdown files they change
  (`.rwf/umbrellas/**/*.md`); where those and the records are on different
  branches, each branch gets a commit with the same message, in dependency
  order (see [Where the Records Live](#where-the-records-live)).

Merges are not RWF commits: a PRELIM merge, a landing merge and a publish
always keep Git's default merge message, such as
`Merge branch 'PRELIM-issue.9.0.4.0' into issue.5.0--umbrella-5`. RWF never
replaces it, because it is how RWF finds which ticket brought a commit into a
branch after the PRELIM branch has been retired: a landing merge is one whose
message merges a `PRELIM-issue.…` branch into a branch that is not a PRELIM
(see
[preliminary feature testing](Workflow_in_a_Nutshell_-_preliminary_feature_testing.md#git-finding-the-ticket-that-brought-a-commit-in)).
