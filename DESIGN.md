# RepoWorkflow Design

Status: design specification for issue #1.  No production implementation is
part of this document commit.

## Goals

RepoWorkflow provides one authoritative implementation of repository workflow
rules that can be reused by multiple repositories without copying CI engines,
policy scripts, tagging logic, or artifact safeguards.

The design must support three execution contexts with equivalent semantics:

1. local developer execution;
2. GitHub Actions;
3. another CI/automation platform.

GitHub-specific YAML is therefore an adapter, not the workflow engine.

## Consumption model

Each consumer adds this repository as a Git submodule using the same directory
name as the repository:

```text
Project/
└── RepoWorkflow/
```

The superproject Gitlink pins an exact RepoWorkflow commit.  This makes the
workflow implementation used by a candidate explicit, reproducible, and
reviewable in the consumer's history.

A consumer may update the submodule only as an explicit repository change.
RepoWorkflow must not silently self-update during validation.

## Layering

### GitHub adapter

`.github/workflows/ci.yml` should be byte-for-byte identical across consumers
whenever technically possible.

It may contain only GitHub-specific responsibilities, including:

- event declarations;
- permissions;
- checkout and recursive submodule initialization;
- GitHub runner/matrix provisioning;
- GitHub artifact upload/download used to transport structured result records;
- GitHub job outputs;
- narrowly authorized GitHub publication operations.

It must not contain project-specific test commands, artifact generators,
version discovery, branch-policy algorithms, result semantics, or project
special cases.

### RepoWorkflow engine

RepoWorkflow owns platform-independent mechanisms and invariants:

- request/version validation;
- exact-candidate validation;
- authoritative terminal-tag eligibility;
- environment lifecycle;
- result-record schema;
- required-result aggregation;
- PASS / FAIL / INCOMPLETE classification;
- branch-policy evaluation;
- repository/Actions-policy evaluation;
- generated-artifact change-set enforcement;
- common tagging rules;
- common serial/parallel execution helpers.

### Consumer configuration

The consumer's `.ci` data describes repository-specific facts.  Configuration
must remain declarative.  When behaviour has meaningful logic, configuration
points to a repository-owned script instead of embedding a miniature program in
JSON.

### Consumer scripts/tests

The consumer owns how its own operations work, including:

- reporting and internally validating its version;
- authoritative validation for each required environment;
- builds and packaging;
- dependency/integration verification;
- artifact generation and independent artifact verification;
- project-specific prerequisite checks.

## Universal CI request guard

`.ci/run-ci-request` is the legacy exact-candidate validation bookkeeping
contract, **not** the current on-demand GitHub trigger. The current on-demand
trigger is `.ci/run`: on `issue-*` branches, a dedicated commit changing this
file explicitly requests hosted stage execution. `.ci/rwf` is a proposed
future name and is not implemented. Other GitHub workflows have independent
triggers. See [CI_INVOCATION_CONTRACT.md](CI_INVOCATION_CONTRACT.md).

Before an authoritative validation run begins, RepoWorkflow must establish all
of the following:

1. `.ci/run-ci-request` exists.
2. It contains a syntactically valid development version.
3. The repository-owned version script succeeds.
4. The version script reports exactly the requested version.
5. The checkout being validated is the exact candidate commit associated with
   the run.
6. The worktree/checkout satisfies the required cleanliness and repository
   provenance rules.
7. The authoritative tag source is current enough to establish eligibility.
8. Neither terminal tag for the development iteration already exists:
   - `v<version>`;
   - `v<version>-CI-FAIL`.

If authoritative tag state cannot be established because the remote, network,
credentials, or required history is unavailable, eligibility is INCOMPLETE.
RepoWorkflow must never infer "untagged" from stale or unavailable evidence.

Under the implemented on-demand GitHub workflow, only a push changing `.ci/run`
on an `issue-*` branch requests that hosted stage. Modification of
`.ci/run-ci-request` does not trigger this workflow. The bookkeeping guard
above remains separate from the invocation mechanism. Dedicated migration,
certification, or legacy Self CI workflows must be evaluated against their
own event filters.

## Version contract

RepoWorkflow must not know where a consumer stores its version.

Each consumer provides one authoritative version script.  That script may read
one file or reconcile several version-bearing files.  Its contract is:

- success means the repository's version state is internally valid;
- stdout reports exactly one canonical development version;
- non-zero exit means version state cannot be accepted.

This permits consumers to derive versions from package metadata, source
headers, project files, plain VERSION files, or multiple synchronized sources
without teaching RepoWorkflow those formats.

RepoWorkflow compares only:

```text
requested version == repository-reported canonical version
```

## Validation contract

### One entry point per environment

Each required environment/capability set declares exactly one repository-owned
authoritative validation script.

RepoWorkflow does not receive a list of individual tests to run.

The validation script decides:

- which tests/checks/builds are authoritative;
- ordering dependencies;
- parallel versus serial execution;
- setup and teardown;
- whether independent checks continue after another check fails;
- repository-specific logging and diagnostics.

RepoWorkflow may provide reusable helpers such as serial and parallel runners.
Those helpers are orchestration primitives; they do not define which project
tests exist.

### Environment matrix

Separate environment entries are justified by genuinely different required
execution conditions, such as:

- operating system;
- runtime family/version;
- desktop/UI capability;
- hardware/device capability;
- other externally meaningful platform requirements.

Test-level parallelism alone is not a reason to create another environment.

Configuration should describe capabilities in platform-neutral terms where
practical.  A GitHub adapter may map those requirements to GitHub runner
labels; another platform may map them differently.

### Result classification

A validation environment produces one structured result associated with the
exact version and commit.

- PASS: all required validation represented by that environment completed and
  passed.
- FAIL: required validation executed and established a genuine source/product
  failure.
- INCOMPLETE: the required result could not be established because of missing
  platform capability, infrastructure, credentials, network, runner,
  prerequisite, or equivalent inability.

Independent required environments must all report before terminal
finalization.  A failing environment does not suppress execution of unrelated
required environments.

## Terminal result tags

For a development version `X`:

- complete required PASS => `vX`;
- complete genuine FAIL => `vX-CI-FAIL`;
- any required INCOMPLETE/missing result => no terminal tag.

Terminal result tags are immutable.  Once either terminal tag exists for a
version, that development iteration is consumed and cannot be rerun as a new
candidate after source changes.  A subsequent source change requires the next
issue iteration.

An infrastructure retry may re-evaluate the same unchanged candidate when no
terminal result has been established.

## Branch policy

Branch-parent and dependency-history protection is a common repository
invariant, not a product-specific Core feature.

Every RWF work branch records its parent once in Git history using the
branch-identity marker defined by
[PARENT_BRANCH_WORKFLOW.md](PARENT_BRANCH_WORKFLOW.md). Branch policy recovers
that parent from Git; repository configuration does not duplicate parent or
integration-target state.

Repository branch policy may declare which dependency branches may contribute
history to a work branch. The shared checker establishes facts from Git history
and rejects undeclared imported history or a pull-request base that differs
from the recovered branch parent.

### Direct issue dependency graph

RepoWorkflow's executable issue graph contains only explicit direct
dependencies.

Each synchronized ticket record contains:

- ticket number;
- exact provider title;
- direct dependencies.

Initiative/Epic/Feature title prefixes are human-facing classification only.
They do not create ownership, membership, readiness, or ordering semantics.

If one issue genuinely requires an output from another, that requirement is
recorded directly. RWF does not infer dependencies from title prefixes, branch
ancestry, naming, or issue prose.

If an ordering relationship can only be described indirectly, inspect the
decomposition and introduce the missing prerequisite task until every real
ordering constraint can be expressed through direct edges.

Only direct blockers are stored. If A depends on B and B depends on C, do not
also store A -> C unless A independently consumes C's interface.

The dependency graph is also the scheduling graph:

- an issue with no unresolved direct dependencies is ready;
- an issue with unresolved direct dependencies is blocked;
- multiple ready issues with no dependency path between them can proceed in
  parallel.

Branch parent remains an independent Git-history fact. A branch may be based on
another branch without creating an issue dependency, and an issue dependency
does not select a branch parent.

The durable synchronized representation and direction-specific authority rules
are defined in [TICKET_STATE.md](TICKET_STATE.md).

## Repository and GitHub Actions policy

RepoWorkflow owns common enforcement that prevents automation from evolving
back into repository-editing machinery.

Common policy should cover, where technically enforceable:

- allowed workflow entry points;
- least-privilege workflow permissions;
- restriction of repository writes to explicitly approved publication paths;
- prohibition of general source/document mutation by CI automation;
- generated-artifact publication as a narrow declared exception;
- detection of unapproved `git commit`/`git push` patterns in workflows;
- consistency of the common GitHub adapter.

Repository-specific exceptions should be minimal, declarative, and reviewable.

## Generated artifacts

A consumer that commits generated artifacts declares each artifact and provides
repository-owned scripts for generation and independent verification.

RepoWorkflow should perform the safety lifecycle:

1. establish the pre-generation repository state;
2. invoke the declared generator;
3. inspect the resulting changed-file set;
4. reject any modification outside the declared output allow-list;
5. invoke the declared independent verifier;
6. record a structured result;
7. permit publication only after all applicable safeguards pass.

Generation and verification scripts must not require GitHub.  They must work
locally and on other CI platforms.

The act of committing/pushing a verified generated artifact to GitHub is a
GitHub publication concern and requires a narrowly scoped GitHub write job.
Repositories with no committed generated artifacts need no artifact-specific
hook.

## Repository-provided configuration and hooks

The exact schema remains subject to contract testing, but RepoWorkflow is
expected to need repository-specific declarations for:

- authoritative version script;
- required environments/capabilities;
- one validation script per environment;
- branch topology and allowed dependencies;
- authoritative integration branch;
- authoritative remote/tag source where it cannot be safely derived;
- optional generated artifacts;
- artifact generators/verifiers and output allow-lists;
- repository-specific prerequisite or integration-validation scripts.

Configuration should point to scripts instead of encoding complex shell logic.

Illustrative only:

```json
{
  "versionScript": "scripts/workflow-version",
  "repository": {
    "integrationBranch": "main",
    "authoritativeRemote": "origin"
  },
  "environments": [
    {
      "id": "windows-desktop",
      "required": true,
      "platform": "windows",
      "capabilities": ["dotnet-10", "node-22", "desktop-ui"],
      "validationScript": "scripts/validate-windows"
    }
  ],
  "artifacts": [
    {
      "id": "generated-output",
      "generator": "scripts/generate-artifact",
      "verifier": "scripts/verify-artifact",
      "outputs": ["path/to/generated.file"],
      "committed": true
    }
  ]
}
```

This example is not yet a frozen schema.

## Parallel/serial helper contract

RepoWorkflow may provide platform-independent helpers for consumer validation
scripts.  At minimum, useful primitives include:

- run a sequence and stop/continue according to explicit policy;
- run independent commands concurrently;
- wait for all independent commands so one failure does not hide others;
- preserve command identity, stdout/stderr, duration, and exit status;
- return deterministic aggregate status;
- distinguish validation failure from declared prerequisite/infrastructure
  inability where the caller supplies that classification.

Consumers remain free to implement their own orchestration when the shared
helpers are insufficient, as long as the environment exposes one authoritative
validation entry point to RepoWorkflow.

## Local/GitHub/other-platform equivalence

The same RepoWorkflow engine and same consumer scripts/configuration must drive
all supported execution contexts.

A platform adapter is allowed to provide only platform-specific mechanics.
Changing execution platform must not alter:

- candidate/version eligibility rules;
- which repository validation is authoritative;
- PASS / FAIL / INCOMPLETE meaning;
- branch-policy semantics;
- artifact output restrictions;
- terminal-tag semantics.

This makes local execution a real authoritative workflow path rather than an
approximation of GitHub Actions.

## Specialized design contracts

The detailed contracts that previously lived in this file are split by
responsibility so each authoritative document remains comfortably below the
project's ~500-line ceiling:

- [TEST_CATALOGUE.md](TEST_CATALOGUE.md) defines the static test catalogue and
  Rosetta translation contract.
- [COMMAND_GRAMMAR.md](COMMAND_GRAMMAR.md) defines the recursive command
  grammar, parsing/completion projection, and diagnostic contract.
- [WORK_GRAPH_METHODOLOGY.md](WORK_GRAPH_METHODOLOGY.md) defines the
  repository-neutral issue-decomposition, shared-capability, dependency, and
  scheduling methodology used to construct maintainable work graphs.
- [WORK_GRAPH_TESTING.md](WORK_GRAPH_TESTING.md) defines the corresponding
  refinement and acceptance checks for those graphs.
- [TEST_ADEQUACY.md](TEST_ADEQUACY.md) defines the universal repository-neutral
  test adequacy and verification gate applied to all coding work and consumers.

## Non-goals

RepoWorkflow must not:

- contain product-specific knowledge of any other repo;
- duplicate each consumer's test suite in shared configuration;
- turn JSON into a scripting language;
- use GitHub Actions as a general repository-editing mechanism;
- silently add fallbacks that weaken required validation;
- infer safety-critical branch, version, or tag facts from weak heuristics when
  a consumer declaration or authoritative check is required.

## Implementation discipline

Implementation starts only after this design has been reviewed against the
existing consumers.

When implementation begins, the work must satisfy the universal gate in
[TEST_ADEQUACY.md](TEST_ADEQUACY.md) in addition to the project-specific
requirements below:

1. establish a specific RED contract test for each invariant;
2. implement the smallest shared mechanism that satisfies the documented
   contract;
3. verify GREEN with independent/nonvolatile oracles;
4. test the causal chain beyond the immediate helper or workflow boundary;
5. pilot one consumer before broad migration;
6. preserve existing authoritative validation coverage during migration;
7. remove old standalone/duplicate workflows only after equivalence has been
   established;
8. for all coding and code-review work, if any requirement, behaviour,
   interface, representation, structure, naming, workflow, or design choice is
   not known with confidence from an authoritative source or explicit user
   direction, do not guess, invent, or fill in the gap.  Stop and ask the user
   before writing code, tests, documentation, tickets, or plans that depend on
   that choice.  Resolve uncertainty at the point it is discovered so later
   work does not need to revisit avoidable assumptions.

Authoritative source and documentation files have a practical hard ceiling of
about 500 lines.  Size pressure is an architectural signal, not a content
budget.  Prefer concise rewrites that preserve complete meaning; otherwise
split by a real responsibility boundary without losing authoritative
information.  See [DOCUMENTATION_STRUCTURE.md](DOCUMENTATION_STRUCTURE.md).

No generated-artifact, branch-policy, integration-validation, or other existing
check should be removed merely because RepoWorkflow has a nominal replacement;
its responsibility must first be mapped and verified in the new path.

## Guarded task-to-release lifecycle

Issue #14 extends this architecture with an explicit state-machine-driven
workflow for task validation, preliminary integration, protected server
integration, stable publication, local/hosted validation reuse, validation audit
records, workflow-aware completion, and local Git guard hooks.

The authoritative lifecycle design is documented in
[`WORKFLOW_LIFECYCLE.md`](WORKFLOW_LIFECYCLE.md).  The corresponding overall,
per-stage, concurrency, platform, and end-to-end test requirements are in
[`TEST_STRATEGY.md`](TEST_STRATEGY.md).  Implementations must preserve the
responsibility boundaries in this document: RepoWorkflow owns generic
workflow/state semantics, while each consumer repository retains its
repository-specific version mutation and validation logic behind declared
adapter contracts.
