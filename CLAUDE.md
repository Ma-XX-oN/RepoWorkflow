# RepoWorkflow notes for Claude

## Worktrees

Don't work in a worktree; work in the active workspace
(`C:/Users/adria/projects/RepoWorkflow`) unless the user asks otherwise. If a
worktree is ever needed, never put it in Temp
(`C:/Users/adria/AppData/Local/Temp/`): Windows cleared it on or before
2026-11-30 and deleted every worktree there with its uncommitted work. Put it
in `C:/Users/adria/projects/`, named `worktree-<name>` or `tmp-<name>`. VS
Code's local history (`%APPDATA%/Code/User/History`) can hold copies of
deleted files that were open in the editor.

## Deferred Workflow in a Nutshell topics

### Top of the to-do list (the user asked 2026-12-03 that this not get lost)

**Multi-OS CI, steps 4-8** (steps 1-3 are decided; see "Platforms and
multi-OS CI" under Other deferred topics):

4. Fan-out: the CI job that claims a ticket starts jobs on the other OSes.
   My proposal, awaiting the user's answer: per-OS claim fields
   `~auto-test-<os>=<duration>[,<deadline>]` replacing `~auto-test`, the same
   take-over rule per field; `ci kickstart <parent-key> <time-limit> <os>`.
5. Fan-in: how jobs know all results are in and which one continues
   (whoever removes the last `~auto-test-<os>` field); step 2.3 must let a
   job continue a claimed entry; a non-default OS has no other `kickstart`
   to take over a field whose job never started.
6. Results and tags when several jobs commit to one PRELIM.
7. Manual tests restricted to an OS (tester on a matching machine; the
   request names it).
8. Cost (Windows and macOS minutes cost more on private repos).

### Gaps in the minimal spec (found 2026-11-30; do these first)

Without these, RWF can't be implemented from the Nutshell alone. My suggested
order: 2, 1, 3.

1. **Tracker adapter interface.** The Nutshell lists `.rwf/repo/tracker`'s
   responsibilities but not its commands, arguments or output. Drafted
   2026-11-27, never written in: JSON lines on stdin/stdout; `tracker read
   <ticket-id>...`, `list`, `create`, `update` (one command or several: open;
   the user said `create` needs no `bump-ver`), `comments <ticket-id>
   [--last <n>]`, `comment <ticket-id>`; `contact` built on `tracker comment`.
   `to-tickets`, `from-tickets` and `contact` depend on it.
2. **Who adds rows to `merge-authorise.csv`.** Only `umbrella make` adds rows
   (its children). Nothing says how tickets directly under `main`/`develop`
   get authorised, or how a row is changed to authorise an addendum. Done
   Checks step 3 refuses a ticket with no row, so as written nothing under
   `main` can merge.
3. **Test catalogue format.** `tests.json` and `tests-replay.json` (since
   2026-12-02; the kind is in the test's name) are named but their entries
   aren't (fields, how a test runs, how a manual test declares its command).
   `rwf test RED`/`GREEN` and the outstanding-tests logic need it.
4. **Retry of a run that never queued.** `.rwf/ci/rwf` carries
   `--remote n`, but not who decides a run wasn't queued, after how long, and
   that they re-push with `n+1`. Test 9 of "GitHub: CMD Branch Execution" in
   the testing doc measured the queueing time (at most 3.6 s); the user agreed
   2026-12-01 to a wait of about 10 times that (30 s) for higher loads.
5. **"Documentation on adding a host"**, which `rwf init repo` points to,
   doesn't exist.
6. **`GitHub_privateReg`'s `ci delay` / `ci cancel`** are "To be decided"
   (see the delayed-execution item below), so manual-test timeouts don't work
   on free private repos.

### Other deferred topics

The user deferred these on 2026-11-25 while revising
`Workflow_in_a_Nutshell.md` (branch `fix-csv-ticket-state`, in the active
workspace since 2026-11-30; it was in a Temp worktree that Windows deleted).
Raise them again if the user doesn't.

- **Test-result file contents** (Testing section; each test now has its own
  `.rwf/ci/test-results/<id-range>/<test-id>.md` whose first line is
  `# Testing <test-name> on issue.<ticket-id>.<Q>.<R>.<S>[-<addendum>]`).
  Open points:
  - What else the file holds; discussion started 2026-11-25. Proposed fields
    (only what Git can't supply): `result:`, `tester:`, `machine:`,
    `environment:` (OS, version, architecture), `runner:` (`local`, or CI with
    a link to the run), `duration:` (required since 2026-12-02, in
    `[[h:]m:]s`, for `kickstart`'s run-time estimate), and `reason:` for
    failures and skips. Decided: full logs are not kept in the repository; they
    stay in CI,
    linked from `runner:`. Field list written into the Nutshell on 2026-11-25;
    still open: environment matching (below).
  - Which environment details to record (OS, OS version, architecture,
    `--machine <info>`) and whether a result counts for any environment.
    Proposed: it counts for the tested commit whatever the environment; the
    environment is for diagnosis; a catalogue entry may list required
    platforms, making "remaining tests" one result per listed platform.
- **`rwf bisect`**: bisect only along tested versions. Proposed: a thin wrapper
  over `git bisect start --first-parent` on the parent branch, since every
  first-parent commit on `main` or an umbrella is a tested, tagged landing
  merge.
- **Delayed execution on free private GitHub repos** (`GitHub_privateReg`
  CI adapter; deferred 2026-11-25). Environment wait timers are refused there
  (HTTP 422), and the one-shot scheduled workflow committed to `main` fails
  because `GITHUB_TOKEN` can't push workflow files (no `workflows`
  permission). The user rejected a GitHub recurring check and a stored PAT.
  Remaining candidates: a local scheduled task per PRELIM on the submitter's
  machine, or `rwf done --remote --poll` polling until the deadline and then
  submitting `rwf umbrella kickstart <parent-key> --remote` (`--timed-out`
  was removed 2026-12-02: timeouts now go by deadlines stored in the queue
  entry) (my lean: poll loop, with a warning when `--poll` isn't given). The
  deferred action now also covers the conflict-resolution timeout. The Nutshell
  marks `GitHub_privateReg`'s `ci delay` and `ci cancel` "To be decided"; the
  tests and the removed one-shot design are in
  `Workflow_in_a_Nutshell_-_preliminary_feature_testing.md`.
- **One file per ticket instead of CSV range files** (Ticket Records). Proposed:
  `.rwf/tickets/<id-range>/<ticket-id>.md`, one `field: value` per line.
  Different tickets then merge without a driver; the driver remains only for
  same-ticket merges and picks one side's whole file by the existing rules
  (identical: accept; same claimant: higher revision wins; same revision,
  different contents: error; two claimants: ownership conflict). Sorting rules
  go; a placeholder replacement becomes a file rename. Only Ticket Records
  (Layout, Ordering and Merging), the driver's `.gitattributes` pattern and the
  Files entries would change, since all access goes through
  `RepoWorkflow/tickets`. Evidence so far: "Ticket Records: CSV Parse Time by
  Size" in the preliminary feature testing doc (parse only). To decide, extend
  `C:/tmp/tickets-timing/timing.py` to compare one 1,000-row range file with
  1,000 per-ticket files: single-ticket lookup time, read-all time, and repo
  size after ~200 single-ticket commits in each layout, before and after
  `git gc`; use the current columns (`claim-history`) and four-part versions.

Written into the Nutshell on 2026-11-30 (uncommitted at the time of
writing): the two branching models (`continuous` default with records on
`rwf/UMBRELLA-main`; `develop` = git-flow with records in code, `develop` not
a ticket, version `X.Y.Z-develop.0.R.0`, `rwf publish (patch|minor|major)`
owner-only, `rwf init repo --flow`, one-time switch), the `rwf/` namespace
(corrected 2026-11-30 by the user: ONLY the orphan UMBRELLA branches go under
`rwf/`; CMD, PAUSE and ABORT branch off the code history and stay unprefixed),
"retire" = delete names, the Commit Messages section (all formats below),
`RWF-TICKETS` placement, and the `incomplete` sync. Decided 2026-11-30:
`<last-issue-version>` / `<last-umbrella-version>` always include the
branch's `[-<addendum>]`; so `RWF-EVIDENCE: <last-issue-version>[ <outcome>]`
and `RWF-TICKETS: <last-issue-version> (<word>)` (`<last-umbrella-version>`
for start/reopen). My own fill-ins there,
flagged to the user: the model is derived from `rwf/UMBRELLA-develop`
existing (not stored); `RWF-TICKETS` words `update` (from-tickets) and
`migrate` (switch).

The user deferred these on 2026-11-28, while still thinking them through;
the items above aside, they are not in the Nutshell yet. "Decided" means the user agreed in
conversation.

- **Rethinking the test categories** (Testing section). Decided: what RWF
  needs tests for is (1) showing a ticket does what it claims (RED/GREEN),
  (2) protecting merged work, since every permanent test keeps running on
  later PRELIMs, and (3) gating merges. The split that changes RWF's behaviour
  is automatic vs manual (kickstart 4.2/4.3, manual-test wait, tester contact), not
  regression vs integration, which the user says had no real reason beyond
  training. Manual tests are integration tests (the GUI shows how the whole
  system works together). Permanent tests are RED/GREEN tests; transient tests
  are for development, probably only speculative verification, and need not
  outlive their use (recoverable from the run's tag).
  WRITTEN INTO THE NUTSHELL 2026-12-02 (Testing section, uncommitted at the
  time of writing): one catalogue `tests.json` (automatic and manual) plus
  `tests-replay.json`/`tests-replay/` ("replay" replaces "temporary": what it
  is matters more than how long it lasts); kind in the name
  (`issue.<id>--…`, `-manual--…`, `-replay--…`); a non-umbrella ticket has
  exactly one permanent test (automatic or manual; manual RED/GREEN agreed),
  an umbrella one or more, only about how its children work together; replay
  tests any number, deleted by the ticket that adds their replacement;
  automatic tests target interfaces, never skip themselves (skip-as-* only
  from manual testers and `--stop-on-fail`); `rwf test
  [--automatic|--manual|--replay] [all|children|family|<test-id>...]`, no IDs
  = current issue's tests, `children` = descendants merged so far; stderr
  `<test-id>: <status>`; exit codes 0 success, 1-19 RWF errors, 20
  skip-as-failed, 21 failed, 22 incomplete (highest wins);
  `stdout`/`stderr`/`exit-code` replace `cmd-results.txt`. My fill-ins,
  CONFIRMED by the user 2026-12-03: status words `Skipped as succeeded`/`Skipped as
  failed`/`Incomplete`/`Replay skipped`; automatic and replay tests run before
  manual; RED/GREEN error if the issue has no tests; only the current ticket's
  replay tests run at `done` (as before for temporary tests); the manual
  tester's report includes `skip-as-…`.
- **Fixing what a completed ticket missed.** Decided: a test failure traced to
  a merged child has one of two causes, decided by the tickets' descriptions:
  (1) the child's testing was incomplete: reopen it (`start --reopen`) and
  extend its existing test, keeping one test under the same name; (2) the
  breakdown left something out: add a new child to the umbrella with
  `umbrella edit`, possibly depending on the child it builds on, with its own
  test. The rejected alternative was putting `<round>` in test names
  (`issue.<id>.<round>-<desc>`), since a second test per ticket breaks the
  one-test rule. Gaps to write up: `umbrella edit` never says a node may be
  added; a fully converted breakdown has no file left, so `edit` must create
  one whose graph may reference the umbrella's existing children (locked),
  an exception to "the graph does not refer to existing tickets"; a completed
  umbrella needs `start --reopen` first. A bug ticket type (below) may
  formalise cause 1.
- **Ticket types.** Decided: tickets have a type; stored as a new `type`
  column in `tickets.csv` and as a tracker label. Types so far: design,
  implementation, bug, experiment, and possibly refactor (refactors get their
  own ticket and keep blame ownership). Experiments are throwaway: never
  merged and never on `main`, though commits may be cherry-picked (a
  cherry-pick makes a new commit on the implementation branch, so blame does
  not point at the experiment; `-x` records the source; tested in
  `C:/tmp/blame-merge-test/run.sh`). Decided 2026-11-28: experiment branches
  are kept for good; nothing merges them, so deleting the branch's name would
  orphan their commits and `git gc` would eventually remove them (the same
  applies to an abandoned ticket's unmerged branch). Open: the full list, whether refactor is a
  type, the test rule per type, and the type of existing rows / whether blank
  is allowed.
- **`RWF-REFORMAT` commits** (instead of a reformat ticket type). Decided: a
  reformat is its own commit with an `RWF-REFORMAT` message; blame and the
  dependency map skip them via `git blame --ignore-rev`, found with
  `git log --grep='^RWF-REFORMAT'` (nothing stored). Verified by a new adapter
  `.rwf/repo/normalize [--lang <language>] <file>`, which prints a file's
  meaningful content; RWF compares its output before and after each changed
  file, and rejects the commit if any differ. Comments are dropped except those
  a tool treats as instructions (`# type: ignore`, `# noqa`, `#!`, …), decided
  per language; the language comes from the extension, then a `#!` line,
  `--lang` overriding; an unsupported language exits with a distinct status
  and RWF accepts the file with a warning naming it. `git diff -w` is not
  enough: it misses a Python dedent that changes behaviour; Python's
  `tokenize` handles `\` continuations, comments and indentation
  (`C:/tmp/reformat-check/tokens.py`). Open: which languages the default
  (installed by `rwf init`, in Python) covers.
- **Dependency map for test selection.** Goal: after a change, re-run only the
  tests that depend on the changed code (fixing the stack re-tests what uses
  it). Idea: per-test coverage (e.g. coverage.py's "who tests what",
  `[run] dynamic_context = test_function`) gives the lines each test runs;
  blame plus the first parent-history merge that brought each commit in gives
  the owning ticket (merge-resolution lines blame the landing merge itself,
  which is the right ticket). Decided: collected only on merges into the
  parent; children's and the parent's tests overlap, giving a detailed map;
  RWF warns when a ticket's test runs another ticket's code without a
  dependency on it (the user liked this). Open: the user wants to understand
  per-language coverage tools first (must work for all languages, not just
  Python; coverage would be a repository adapter); how the map is generated.
  I suggested keeping a full run as a backstop; the user thinks the overlap
  makes that unnecessary.
  DECIDED 2026-12-02 (don't rehash): the map may only skip a test whose
  covered code hasn't changed since its last applicable result. It must never
  skip a test because another test (e.g. the umbrella's) covers the same
  code, not even at 100% line or branch coverage: coverage shows what code
  ran, not what was asserted. Examples that settled it: a child's
  `clamp(x) = min(x, LIMIT)` tested with `clamp(50) == 10`; the umbrella
  calls `clamp(5)`, covering every line; `LIMIT` changed from 10 to 100 breaks
  the child's test but not the umbrella's, and the coverage map doesn't change,
  so skipping the child's test would ship the bug. And `sign(x)` called with
  -5 and 5 but no `assert` reaches 100% branch coverage while checking nothing.
  Line coverage also misses multi-condition lines (`if a and b:`, `p if c
  else q`); branch coverage (LCOV `BRDA`, coverage.py `--branch`) is stricter
  but still can't show assertions. Mutation testing measures that but is far
  too slow per PRELIM (at most an occasional quality check). 100% line
  coverage by a ticket's own test is a fair minimum for completeness, not a
  sufficient one.
  Commit-to-ticket lookup tested 2026-11-28 ("Git: Finding the Ticket That
  Brought a Commit In" in the preliminary feature testing doc): walk the
  branch's first-parent history to the first commit whose first parent doesn't
  contain the target, recurse into that merge's second parent, and take the
  ticket of the last landing merge passed; works through PRELIMs and nested
  umbrellas. Landing merges can be recognised by Git's default merge message
  (`Merge branch 'PRELIM-issue.<id>.…'`) or by version tags (landing merge has
  the parent's passing tag, its second parent the ticket's); both gave the
  same owners. Decided 2026-11-28: use the merge messages (faster: one Git
  call vs two; immutable; no reliance on fetched tags), so RWF must never
  replace Git's default merge message on PRELIM and landing merges. Decided
  the same day: branch names matter less than the user thought (deleting only
  removes the name; merged commits and the graph stay), so completed tickets'
  PRELIM branch names may be deleted. The user defined "retire" (Done) as
  exactly that: the branch names are deleted, nothing else; the Nutshell
  doesn't say so yet. My lookup test repos did not follow the Done examples'
  branching scheme (run.sh even used `UMBRELLA.660` as a code branch); the
  user called this out, so rebuild them from the Done examples before relying
  on them. Experiment branches are the exception (kept, see Ticket types).
  Coverage tools found 2026-11-28: coverage.py "who tests what" (per-test
  contexts; `coverage json --show-contexts`, per-function regions correct
  from 7.17.4); diff-cover (changed-line coverage from Cobertura, Clover,
  JaCoCo XML or LCOV, so any language that produces those); diff-cover-js;
  LCOV `TN:` per-test sections; for llvm-cov, gcov, c8 and Jest no per-test
  switch was found, the usual approach being one coverage file per test run.
  Demo: `C:/tmp/coverage-demo/run.sh` (venv there, coverage 7.17.5,
  diff-cover 11.0.5) with `report.py` mapping an issue's changed lines and
  functions to the tests that ran them.
  Decided 2026-11-28: the generic approach (the coverage adapter runs each
  test on its own and keeps its coverage) is fine, but every language's output
  must be normalised to one format RWF treats as standard; no mix of styles.
  Decided: LCOV, one `TN:` section per test (the only common format that
  holds per-test data; loses columns, statement structure and MC/DC).
  Decided 2026-11-28 for commit messages: all `RWF-` keys ALL CAPS
  (`RWF-BRANCH`, `RWF-PARENT`, `RWF-VERSION`, `RWF-EVIDENCE`, …); identity
  commit `RWF-BRANCH: <key> RWF-PARENT: <parent-key> (<parent's version at the
  branch point>)`; `RWF-VERSION: umbrella align|issue next|umbrella next`;
  `RWF-EVIDENCE: issue.<id>.<Q>.<R>.<S>[-<addendum>]`; `incomplete` is
  recorded (in the test-result file) on the server only, so the Testing
  table and the `result:` row must be synced. None of this is in the
  Nutshell yet.
  Decided 2026-11-29: ticket-record changes get their own commit,
  `RWF-TICKETS: issue.<id>.<Q>.<R>.<S>[-<addendum>] (<word>)`, word = the
  tickets operation (start, reopen, resume, reclaim, pause, abort, done, add);
  `RWF-TICKETS` joins the non-code commits in the code-change rule. `start`
  and `reopen` are committed on the PARENT (with the parent's version, e.g.
  `RWF-TICKETS: issue.5.0.-1.0 (start)` on `issue.5.0`), before the new branch
  is made from it, so other branches see the start (changes the Nutshell's
  `tickets start` "current branch's ticket"); `resume`/`reclaim`/`pause`/
  `abort` stay on the issue branch; `done` goes on the landing PRELIM
  (`RWF-TICKETS: issue.9.0.4.1 (done)`); `add` on the umbrella's branch. A
  start commit on the parent needs a pull first if the server's parent moved.
  SUPERSEDED the same day (main's branch protection would refuse a direct
  push, and a CI job is too slow: "if I want to start now, I want to start
  now"): ticket records live ONLY on `UMBRELLA-main` (never deleted), for
  every ticket at every depth; no copy on code branches, no per-umbrella
  copies. All `RWF-TICKETS` commits go there (compare-and-swap push, like the
  queue); the version in the message still comes from the ticket's branch and
  links the record to the code's tags. A landing's atomic push also includes
  `UMBRELLA-main`. The tickets.csv merge driver stays, used on `UMBRELLA-main`
  to replay offline/local commits onto a newer server copy. Old ticket states
  are in `UMBRELLA-main`'s own history (same repository, unrelated history).
  Nutshell changes needed: Ticket Records, Files, the atomic landing push,
  `tickets start`'s "current branch".
  SUPERSEDED AGAIN 2026-11-29: a permanent buffer umbrella between `main` and
  all work (option (a), like git-flow's develop). Only the owner
  (`.rwf/repo/owner.txt`) merges into `main`, whenever they choose (weekly,
  yearly, ...): a "release" merge of the buffer's tip, tagged with the next
  stable version, completing nothing; the buffer is never completed and its
  UMBRELLA branch never deleted; afterwards the buffer takes main's version
  with `version align`. So nothing starts directly under `main`, records stay
  in the code (`tickets.csv` on code branches, `start`/`reopen` committed on
  the parent, which is never `main`), no orphan copy, no protection exception.
  Open: the release's bump (owner chooses at release time?), and `RC<N>`
  release-candidate versions (the user raised them; not yet designed).
  The user is reconsidering records on UMBRELLA-main (worry: community
  pushback, it's unusual; precedents: Gerrit NoteDb, git-bug, git-native-issue,
  git-appraise, gh-pages). Comparison built 2026-11-29:
  `C:/tmp/done-example-test/build2.sh <dir> code|orphan` (+ tickets-merge.sh
  stand-in driver, lookup2.sh); repos `records-in-code/` and
  `records-on-umbrella-main/` with `*-graph.txt` and `*-owners.txt`. Findings:
  `RWF-TICKETS: <parent version> (start)` doesn't say WHICH ticket started
  (two identical "issue.5.0.-1.0 (start)" lines); the code variant needed the
  merge driver (adjacent rows 9/10 in umbrella 5's PRELIM merge); the
  buffer's own commits get no owner (release merge isn't a landing).
  Performance compared 2026-11-30 (`C:/tmp/storage-bench/bench.py`, logs
  `single-offline.log`, `concurrent.log`, `growth.log`): no meaningful
  difference. Single worker ~3.5 s per ticket in both (Git process start-up
  dominates); 2/4/8 concurrent workers: same rejections and driver runs, the
  UMBRELLA-main variant 2-5% slower (two merges per retried done); both
  degrade under contention (8 workers slower in total than 1) because every
  start/done pushes one shared branch; contested start: 1 of 8 succeeds in
  both; offline start: accepted when untouched, refused (ownership conflict)
  when someone else started it, in both; 300 tickets: same repo size (~676
  KiB after gc), git log < 100 ms in both. In the testing doc as "Ticket
  Records: Storage in the Code vs on `rwf/UMBRELLA-main`". The user: the
  choice comes down to familiarity and security.
  Deferred idea: local (placeholder) tickets stored git-bug style in hidden
  refs (`refs/bugs/`), which a default clone doesn't fetch.
  Decided 2026-11-29: RWF's metadata branches move under `refs/heads/rwf/`
  (`rwf/UMBRELLA-*`, `rwf/CMD-*`, `rwf/PAUSE-*`, `rwf/ABORT-*`); issue and
  PRELIM branches stay (they are data, not metadata). Fetched by a default
  clone; a host rule on `rwf/**` can block deletion. Version messages:
  `RWF-VERSION: umbrella align (from <last-issue-version>)`,
  `RWF-VERSION: issue next (from <last-issue-version>)`,
  `RWF-VERSION: umbrella next (<last-issue-version> into <last-umbrella-version>)`
  ("last" = the version current before the commit); whether to also show the
  version set is undecided. The user's direction: default to records on
  `rwf/UMBRELLA-main`, with a one-time migration to the in-code variant
  (which they call "more secure") later; not finally decided. Migration
  (decided: option (a)): one commit copies `tickets.csv` from
  `rwf/UMBRELLA-main` into the code and switches the setting, then the buffer
  ticket is created; allowed only when no ticket directly under `main` is
  active (their identity commits say `RWF-PARENT: main` and can't change).
  Old records stay in `rwf/UMBRELLA-main`'s history, linked by version.
  Also decided 2026-11-29: start/reopen words name the ticket, e.g.
  `RWF-TICKETS: issue.5.0.-1.0 (start issue.9.0)`; version messages do NOT
  show the version they set; RC versions, issue-version sorting and the
  release bump are deferred (user not sure yet); the example scripts go into
  the preliminary feature testing doc once the user agrees with them.
  An unchanged retry (e.g. p2.3) reuses the version; run on the server it
  records its own incomplete evidence, so p2.3 does get its own
  RWF-EVIDENCE commit (the user confirmed this after first doubting it).
  RWF-EVIDENCE shows the run's outcome after the version:
  `RWF-EVIDENCE: issue.9.0.1.0 FAIL` (FAIL, SKIP-FAIL, SKIP-SUCCEED,
  INCOMPLETE; nothing for success). Open: the tag for skip-as-succeeded is
  `-CI-SKIP`; match the message to it, or rename the tag? Proposed by the user: an `rwf log` command that hides RWF-
  commits while keeping the graph. `git log --invert-grep` drops the merge
  connectors; filtering the rendered lines works (user's PCRE pattern; test:
  `C:/tmp/done-example-test/rwf-log-filter-test.sh`). Git Bash's grep 3.0
  uses PCRE1, where subroutine calls are atomic, so a lazy `(?<graph>…+?)`
  called as `(?&graph)` can't grow; a greedy `(?:(?&colour)[|* ]+)*` works.
  SUPERSEDED 2026-11-30: line filtering can't keep Git's edge colours right;
  the working `rwf log` prototype grafts around hidden commits with temporary
  replacement commits (GIT_REPLACE_REF_BASE=refs/rwf-log/) so Git draws the
  filtered history itself; `--show`/`--hide` with KEY or KEY:SUBKIND.
  Recorded in the testing doc ("Git: Hiding RWF Commits From a Log Graph");
  script `C:/tmp/done-example-test/rwf-log2.pl` (Perl); must be converted to
  Python for rwf later. Open: labels of refs whose tip is hidden, terminal
  colour detection untested, speed on large histories.
  Faithful rebuild of the Done "longer example" (2026-11-28):
  `C:/tmp/done-example-test/build.sh <dir> keep|retire` and `lookup.sh <dir>`;
  repos `kept/` and `retired/` (identical hashes; retired has no PRELIM
  names). Fillers it had to add are listed in its header. The lookup must skip
  merges "into PRELIM-…" (a PRELIM merge of an earlier PRELIM also says
  `Merge branch 'PRELIM-…'`). Spec gaps it exposed: p2.3 (unchanged retry,
  incomplete) leaves no commit; where `incomplete` is recorded (Testing says
  "server only", but `result:` has no `incomplete`); whether an umbrella's own
  version counts as tested/unchanged when it goes to its PRELIM (I used S+1:
  4.0.1-issue.5.0.3.1).
- **`rwf remove` / `rwf readd <ticket-id>`** (deferred 2026-11-30; develop
  model only). Purpose: surgically take a ticket's implementation out of
  `develop` (and put it back) before `publish`. The user agrees with my sketch
  but it needs fleshing out: `remove` reverts the ticket's landing merge on
  `develop` (`git revert -m 1 <landing merge>`, found by the merge-message
  lookup); `readd` reverts that revert; each its own commit with an `RWF-`
  key (e.g. `RWF-REMOVE: issue.9.0`, `RWF-READD: issue.9.0`); counts as a
  landing for develop's version (R+1). Open: does the ticket's record change,
  and can a ticket whose code others built on be removed?
- **Seeded random tests.** Decided: a long-running test may offer a short
  randomized run; a fresh seed every run (finding a new edge case is the point,
  even if it blocks a merge); seed 0 means the long run; the seed is recorded
  in the test evidence; the long run happens on the ticket that created the
  test or any descendant, the short run everywhere else. Open: whether a
  ticket blocked by an unrelated random failure waits for the fix or may
  proceed once the failure is shown to be unrelated. Proposed 2026-12-05:
  the quarantine rule (see "Test selection on a PRELIM") answers it.
- **Several `active/` entries at once** (raised by the user 2026-12-02). If
  only dependent tests are run (see the dependency map above), could the
  PRELIM queue hold several tickets in `active/` at once, when none depends
  directly or indirectly on another? Today `active/` holds zero or one, so a
  later merge can't invalidate the results being collected.
- **Platforms and multi-OS CI** (in design 2026-12-02; the user wants it done
  now and right; nothing written into the Nutshell yet). Decided so far:
  - Platform string: `<fact>=<value>[<range>]` facts joined by `/`, any order;
    an omitted fact means any. Ranges in interval notation (`[`/`]`
    inclusive, `(`/`)` exclusive, empty bound unbounded); a single version
    also matches versions under it (`[24.04]` matches 24.04.1, compared by
    whole parts); parts compare numerically when both numeric, else as text.
  - Schema `.rwf/ci/platforms.json`: fact names, which carry versions,
    optional allowed values, dependencies between facts (e.g. `distro` only
    with `os=linux`); rejects anything else (catches typos). For now tests may
    constrain only `os` (anything needing a desktop is a manual test anyway);
    `arch` is recorded but not constrainable. Each declared OS maps to a CI
    runner label, exactly one marked `default`, e.g.
    `"linux": {"runner": "ubuntu-24.04", "default": true}`.
  - Detector: repository adapter `.rwf/repo/platform`, tailored per repo,
    prints the machine as a platform string with point versions; a fact may
    repeat (two GPUs: match if any). Recorded in a result's `platform:` field,
    replacing `environment:`; `machine:` and `--machine` are dropped (host
    names can identify people and stay in Git history).
  - Each test's catalogue entry: `"platforms": [<platform-string>...]`;
    missing or empty means platform-independent. `rwf test` runs only tests
    matching the detected platform; `--platform <string>` narrows further and
    must match the detected platform.
  - Results: one file per test per OS,
    `test-results/<id-range>/<test-id>/<os>.md`, title `# Testing <test-name>
    on <version> (<os>)`; parallel jobs write different files, so no merge
    conflicts.
  - What runs where: OS-specific tests on each declared OS their `platforms`
    match; agnostic tests on the default OS, widened to all declared OSes (1)
    for a PRELIM whose parent is `main` (continuous) or `develop` (develop
    model), (2) when the ticket's new `platforms` field (blank, `all`, or OS
    keys; tracker label `rwf-platforms:…`) asks, (3) later via the dependency
    map. `rwf publish` merges directly when all-OS results apply to
    `develop`'s tip, otherwise runs the outstanding ones first.
  - Still to design: 4 fan-out (the claiming run dispatches one job per other
    needed OS and runs its own share), 5 fan-in (the job that finds nothing
    outstanding continues; step 2.3 must let it continue a claimed entry; the
    deadline is the latest cut-off of the dispatched jobs; per-job hand-off),
    6 evidence and tags from parallel jobs, 7 manual tests with `platforms`
    (tester on a matching machine; the request names it), 8 cost (Windows and
    macOS minutes cost more on private repos).
- **Decomposition rules** (2026-12-03/04; the user wants them in the Nutshell
  once settled). Agreed so far:
  1. A ticket's claim must be observable through public interfaces, its own
     or its dependencies'. A piece observable only through internal state is
     too small; join it with its counterpart (push and pop are one ticket;
     peek, size and is_empty depend on it).
  2. Needing several independent tests means a ticket is too big (already in
     the Nutshell).
  3. A property spanning siblings requires a dependency edge between them;
     the dependent owns the test and runs it on its own PRELIM, before it
     merges. My `requires` selection rule was rejected 2026-12-03 as
     event-like.
  4. Each child incorporates and integrates with what it depends on (the
     user's distinction: incorporating = merging in, integrating = wiring in
     and using). The umbrella is the feature that first needs the object
     (e.g. undo needing a stack): it specifies the API (class, free functions
     or UI) and its recording, its children implement it, and its own work is
     the wiring, after the children it uses have landed. Check that the
     Nutshell allows an umbrella's own commits after its children land.
  5. Agreed 2026-12-04: pieces that share private state (push and peek share
     `self.items`) are built in dependency order or kept in one ticket, never
     speculated. Speculating the others is DEFERRED (see "Playback and
     speculative implementation" below).
  The umbrella's recording holds the minimal requirements; children add edge
  cases; a missing case found later goes back into the umbrella's recording.
  Seeded random tests belong to the umbrella or a later independent ticket,
  never to a child being speculated (a fixed recording can't follow a fresh
  seed). My reading: under verify-and-stop (below), an umbrella's test no
  longer blocks children's PRELIMs while RED, since unclaimed functions stop
  the run with success. DECIDED 2026-12-05: one recording per child "for
  now", as the Nutshell's Testing intro (~L2028-2035) already implies. The
  user had floated "one test to rule them all" (the umbrella's recording, in
  dependency order, as every child's RED/GREEN test); under verify-and-stop
  that would force siblings to land in the recording's line order. Also open:
  Pact-style provider states (a named starting state set by a hook; it would
  specify internals, which the user calls bad design), and whether calls from
  the called side back to the caller (callbacks; the user's "throwup") are in
  scope.
- **Test selection on a PRELIM** (2026-12-03). Agreed: a PRELIM runs the
  ticket's own tests plus the tests whose coverage reaches code the merge
  changed; new code nothing calls yet triggers only the ticket's own tests.
  Until the dependency map exists, and for changes coverage can't see
  (configuration, data, build files, the catalogues), the full suite runs.
  This replaces the Testing intro's "every permanent test … keeps running on
  later PRELIMs". Coverage is recorded per function (LCOV `FN`/`FNDA`), not
  per line: a change anywhere in a function selects every test that ran it,
  so insertions vs replacements stop mattering (the user: another reason to
  keep functions small; the map may need a rebuild if insertions were tracked
  as replacements). The map is the union of all OSes' coverage, each function
  tagged with the OSes that ran it; a test runs only on the OSes where it
  covers changed code. Completeness check: the family's tests together
  (children and umbrella), per OS, must reach every line of code; exemptions
  near empty, mainly assertions (the user: "defensive" code must be
  reachable, and even exotic failures can be injected). Assertions are kept
  out of the map: an assertions-off run where the language allows it,
  otherwise assertions erased keeping line numbers, done by the coverage
  adapter; an assertion with side effects is a bug, reported as an error.
  Test-impact-analysis safety rules, discussed 2026-12-05: "new tests always
  run" needs nothing in RWF, since a new test belongs to the ticket adding it,
  which always runs its own tests. "Previously failing tests always run"
  tightens the DECIDED skip rule (dependency-map item) to: skip a test only
  when its *latest* result passed and its covered code hasn't changed since
  then (corrected 2026-12-05: "since its last passing result" would skip a
  test that passed Monday and failed Tuesday with its code unchanged). A test
  can start failing with its covered code unchanged because of something
  outside the repository: the runner's OS image, an unpinned dependency, an
  external service, the date, a seeded random test's new case, or a
  dependency the map missed. Quarantine (the user's idea: a failing test
  mustn't block unrelated merges; the mark is my proposal, recorded at the
  user's request): the failure goes to a ticket (reopen the owner, or a bug
  ticket if systemic); the test's catalogue entry is marked, e.g.
  `"known-failure": "<ticket-id>"`; while marked it still runs and its
  result is recorded with a warning, but it blocks only the ticket that fixes
  it, which clears the mark and can merge only when the test passes. This
  also answers the seeded-random-tests open question (an unrelated random
  failure no longer blocks other tickets). Open: who may set the mark, since
  anyone blocked could otherwise mark a test to get through the gate.
  Options: the repository owner; the owner of the ticket the mark names; and,
  with either, the mark as its own commit naming an open ticket, visible in
  review. The full-run backstop: the user says
  silent decay means the map wasn't maintained correctly; to be investigated
  (candidates: seeded random tests covering different code per seed, code
  chosen by data or reflection, generated code).
- **Replay contract:** [REPLAY.md](REPLAY.md) consolidates the interface
  design. Earlier notes below preserve historical decisions and unresolved
  questions; some terminology has since been superseded.
- **Replay engine, simplified from #518** (2026-12-04; the user finds #518
  too complicated; its text is saved in `C:/tmp/issue518.md`). Decided:
  - Replay is dumb playback and can't handle non-deterministic behaviour.
    #518's before/after state is dropped: writing recorded state into an
    object specifies its internals (bad design, the user says). Cost: changes
    a function makes to its arguments (e.g. `fill(lst)`) aren't checked; add
    only if a real case needs it.
  - API (Python sketch): `Replay(function_map)` (keys qualified, e.g.
    `Stack.push`); `load(file_or_jsonl)`, which checks every `fn` against the
    map so typos fail at load; `replay()`, which makes the recording's calls
    in order; `receive(fn, obj_or_free, name, *args, **kwargs)`, called by the
    decorator's wrapper; `record()` (still unsure; needs a `save()`, not
    `load()`). `send()`/`source()` dropped: just another way to make the
    recorded calls, and code in a `src` line goes stale.
  - JSONL, one call per line: `obj` (absent = free function; a class name for
    constructors; an object variable otherwise), `fn` (required), `pargs`,
    `nargs`, `result` (absent = `None`), `exception` (by name), `ctor` to bind
    a constructed object. Variables as objects (`{"var": "obj1"}`), not
    `$`-prefixed strings, which collide with real strings; first use binds,
    later uses check identity. Types as `{"type": …, "value": …}`; without
    `value`, any value of that type (for non-deterministic results).
  - Decorator `@replay` on every API function (the user's name, replacing my
    `@receives`). A child claims a function by adding `implemented=True`, so
    each child edits only its own functions; a shared `implemented(...)` list
    in the tester conflicts on every sibling landing (Git conflicts on
    adjacent lines too). A body not yet written is
    `raise NotImplementedError` (`raise NotImplemented` is a TypeError: it's
    a constant). `done` strips the decorators like assertions, with no effect
    on the final code. My suggestion: the umbrella's `done` refuses while any
    function lacks `implemented=True`.
  - Semantics, verify-and-stop: claimed and written: verify the parameters,
    run, verify the result (`VerificationFailed`, possibly split into
    parameter and result, is a failure); claimed but the body raises
    `NotImplementedError`: failure (RED, at the function's own line even when
    the result is `None`); unclaimed: `NotYetImplemented`, a success, and the
    run stops. RED must fail, so RWF flags a recording that stops before the
    ticket's own functions. My suggestions: report where the run stopped (line
    N of M); name the exceptions so they don't clash with Python's
    `NotImplemented`. The engine never builds values, only compares, so C++
    needs only a per-type "write as JSON", not a registry for building
    objects and exceptions (C++26 reflection, P2996, is only in GCC 16 among
    mainline compilers).
  - Nested calls: tests look only at the surface, the calls the test itself
    makes; internal calls underneath are ignored (agreed 2026-12-05). A
    global depth counter in the wrapper tells them apart (one is enough,
    since these runs are isolated and single-threaded): a depth-0 call to a
    claimed function uses a line; a nested call to a claimed function just
    runs; any call to an unclaimed function stops the run
    (`NotYetImplemented`). Record mode needs the counter too, or `push_all`
    calling `push` is logged twice.
  - No playback for now: unclaimed functions stop the run, and nothing
    returns recorded results. Playback and speculation are DEFERRED;
    everything learned about them is in the "Playback and speculative
    implementation" item below.
- **Prior art** (researched 2026-12-03). The PRELIM queue is the "not rocket
  science rule" (bors, GitHub merge queue, GitLab merge trains, Zuul)
  generalised to nested umbrellas; umbrellas are epic or integration branches
  (linux-next for the integrate step); test selection is test impact
  analysis (Microsoft, Launchable); `platforms` resembles Bazel's
  `target_compatible_with`; replay is contract testing (Pact); isolation and
  integration runs are Fowler's solitary and sociable tests. Rejected by the
  user: Rust's target tiers (building doesn't check behaviour against the OS
  API) and building on Zuul (RWF must stay CI- and tracker-independent).
  Closest whole systems found: Zuul, Trunk's parallel merge queue,
  Graphite's stack-aware queue, AgentQueue, brat; none has nested gated
  integration levels, evidence and versions in Git, manual-test gates, or a
  Git-only command protocol. Open: whether the Nutshell names its prior art.
- **Nutshell consistency update plan** (mine, shown to the user 2026-12-03):
  settle the open decisions first; give the user an inventory (decision →
  section → lines) before editing; write in dependency order (testing
  definitions, results, queue and `kickstart`, then Done, `publish`, the CI
  adapter and Files); afterwards check terms, anchors, links and step
  numbers; commit per topic when told.
- **Playback and speculative implementation** (DEFERRED by the user
  2026-12-04; kept so a restart doesn't begin from scratch). Speculation =
  writing and checking a ticket before a ticket it depends on has landed,
  with the missing code's answers played back from a recording. Learned:
  - Two sides, as in Pact. The implementer of an API shows its real code
    gives the recorded answers: `replay()` makes the recorded calls (this
    part is kept, as verify-and-stop). The API user shows it calls the API
    as recorded and does the right thing with the recorded answers. Both
    must use the same recording, or the user is built on answers nobody
    checked (Pact's "false confidence").
  - The API user's side needs: its real code's calls to reach `receive()`,
    so the public name must be the wrapper (the decorator does this); an end
    check that every line was read, since a forgotten final call such as
    `close()` has no later call to mismatch (Pact reports it as "Missing
    requests"); and acceptance that the recording fixes the user's exact call
    order.
  - Playback supplies only return values and exceptions, never state. A
    real function reading `self`, a global, a file, a database, a cache, or
    an argument the dependency would have changed (e.g. `fill(lst)`) sees
    nothing. Traced 2026-12-04: a speculative `peek` against played-back
    `push` finds `self.items` empty (the user: "a real blow to speculative
    execution"). So speculation only works for a dependency the dependent
    uses purely through calls. Pieces with no dependency between them need
    no speculation; they're built in parallel anyway.
  - How a dependent gets played-back answers (the user's model, corrected
    2026-12-05): the dependency has its own recording. Example, a stack built
    on a fixed-size array: the stack is implemented (it keeps its own count,
    since it uses only part of the array) while the array is deferred. The
    array's recording, for a stack test that pushes 3 and then peeks:
    `{"obj": "Array", "fn": "__init__", "pargs": [10], "ctor": {"var": "a"}}`,
    `{"obj": {"var": "a"}, "fn": "set", "pargs": [0, 3]}`,
    `{"obj": {"var": "a"}, "fn": "get", "pargs": [0], "result": 3}`.
    One recording per instance the API works on (the user, 2026-12-05), not
    per API: each instance's calls are ordered only within its own
    recording, so a dependent using two arrays may interleave them freely;
    safe because instances that can be played back share no state. The
    `ctor` line binds each new instance to its recording. Free functions,
    having no instance, need their own rule (e.g. one recording per
    function). A call to a played-back function takes the next line of its
    instance's recording at any depth, since it needs an answer either way:
    the stack's call to `set` inside `push` takes the array's next line (the
    global depth counter only governs claimed functions; my earlier "one
    counter per API" was wrong). The array's ticket runs the same file
    against the real array, so the answers the stack was built on get
    checked; once the array lands, the stack's test just uses the real
    array. The alternative, array calls held inline in the
    stack's recording (the user's earlier `internal` format, e.g. `{"fn":
    "peek", "internal": [{"fn": "size", "result": 1}], "result": 3}`), would
    have to choose, once the array lands, between skipping those lines (never
    checked) and verifying them (brittle).
  - Costs that remain: the dependency's recording dictates which calls the
    dependent makes and in what order (it's specific to that dependent, like
    Pact's consumer-driven contracts). It is, by nature, the dependent's
    underlying calls, which the surface-only rule otherwise hides; that
    exposure lasts only while the dependency is played back. It needs the
    end check, since real code drives it; and playback builds values again,
    so C++ needs a type registry to construct objects and exceptions from
    JSON.
  - Rejected ways to supply state: #518's before/after (writing recorded
    state into the object) and Pact-style provider states both specify
    internals, which the user calls bad design.
  - Playing back unclaimed top-level lines (the user's first direction) only
    helps to step past independent siblings' lines in one shared recording;
    for a dependent like `peek` it gives false failures or empty successes,
    not feedback.
  - Not playable: seeded random tests (each seed makes different calls) and
    exact non-deterministic values (check the type only).
  - Designs explored and replaced on the way: "eat" calls on the called
    side, inserted and stripped by `done` (replaced by the decorator);
    separate caller and called playback instances (merged into one
    `Replay`); `send()`/`source()` (dropped).
