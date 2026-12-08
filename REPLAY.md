# Replay — Executable API Contracts

Status: working design; agreed behavior, proposals, and deferred decisions are
distinguished below. This document does not assert an implemented engine.

Scope: Replay's black-box API contract and execution semantics. [Workflow in a
Nutshell](Workflow_in_a_Nutshell.md) owns RWF's test catalogue, ticket lifecycle,
and merge rules. [CLAUDE.md](CLAUDE.md) retains earlier design discussions.

## Purpose

Replay describes and checks interactions with an API: object methods, free
functions, libraries, services, or other callable boundaries. A recording can
be specified before implementation, or captured from an existing system for
refactoring or migration. Recorded behavior is not automatically correct.

Replay cares about observable inputs, outputs, exceptions, object identity,
and required call order. It does not inspect or set private implementation
state. The test harness can establish initial conditions outside Replay.

A **consumer** uses an API. A **provider** implements that API. Both can be
ordinary objects in the same process; HTTP is only another API representation.

## Consumer and provider perspectives

The names below were proposed on December 8, 2026, not yet finalized.

- `test_usage()`: Run the real consumer. Intercept its provider calls, check
  them against the recording, and supply the recorded outputs or exceptions.
  Check operation, parameters, instance-specific order, and that expected
  interactions have been consumed. The consumer's own test also checks its
  higher-level behavior.
- `test_implementation()`: Call the real provider with the recorded interactions.
  Check that it accepts the specified calls and returns the specified outputs
  or exceptions. This verifies the API contract, not internal state.

These are **two directions against the same recording**. For speculative
execution, the consumer can use playback before the provider exists. When
implemented, the provider verifies the same recording. RWF subsequently tests
consumer and provider together using the real implementation; isolated
verification of both sides does not replace integration.

The current Nutshell describes provider `test()` and consumer `replay()`.
An older Python sketch also uses `replay()` for provider-side invocation.
The proposed names distinguish these operations, but that public API naming
difference remains open.

## JSONL recording

The working format is JSON Lines: one interaction per line.

- `fn`: required function identifier; checked against known API functions
  when loading.
- `obj`: optional object identifier; absent for free functions, a class name
  for construction, or a bound variable for an instance method.
- `pargs` and `nargs`: positional and named arguments.
- `result`: expected return value; omission denotes `None`.
- `exception`: expected exception, identified by name.
- `ctor`: binds a newly constructed object to a variable.

References use objects such as `{"var":"a"}`, rather than magic string
prefixes. The first use binds the reference; later uses check object identity.
A typed expectation uses `{"type":..., "value":...}`. Omitting `value`
checks only the type, rather than an exact non-deterministic result.

Example: an array contract exercised by a stack.

```jsonl
{"obj":"Array","fn":"__init__","pargs":[10],"ctor":{"var":"a"}}
{"obj":{"var":"a"},"fn":"set","pargs":[0,3]}
{"obj":{"var":"a"},"fn":"get","pargs":[0],"result":3}
```

The example does not define how the array stores its values.

The agreed speculative design uses **one recording per object instance**,
not one shared order across all instances. Calls for one instance follow its
recording; independent instances can interleave their calls. Playback assumes
that the instances do not share unrecorded effects. A rule for free-function
recording scope remains open.

## Working Python interface

The December 4 sketch has these elements, without freezing the API:

- `Replay(function_map)`: map qualified function names to implementations.
- `load(file_or_jsonl)`: load a recording; reject unknown functions.
- `@replay`: wrapper for intercepted API methods.
- `implemented=True`: claim a function for implementation.
- `receive(fn, obj_or_free, name, *args, **kwargs)`: wrapper interception.
- `record()`: capture interactions; `save()` and persistence are unsettled.

`send()` and `source()` were removed from the sketch. Earlier `replay()`
naming is ambiguous across the two contract directions, as noted above.

## Errors, control flow, and completeness

- `Replay.UnclaimedFunction`: function not claimed; a control-flow
  interruption, neither pass nor fail.
- Python's built-in `NotImplementedError`: a claimed function body is
  unfinished; verification fails. No Replay-specific subclass is required.
- `Replay.VerificationError`: actual behavior contradicts a recorded
  expectation; verification fails.

Python's `NotImplemented` singleton is not an exception.

An unclaimed function interrupts verification. The recording's unvisited
interactions are **not verified**, so an interrupted whole recording must not
be declared PASS. The earlier *verify-and-stop* wording that treated this
stop as successful is superseded by the agreed neutral-control-flow rule.
Ticket-scoped RED/GREEN requirements and result aggregation are separate
RWF acceptance questions.

For provider verification, top-level calls made by the test consume recording
entries. Nested calls among claimed functions execute normally but do not
consume another top-level entry. An unclaimed nested function interrupts.

In consumer playback, every intercepted call to a missing dependency consumes
the next interaction in that dependency instance's recording, including when
it originates inside a higher-level consumer method. Thread and concurrency
semantics are not specified.

## Boundaries and deferred design

- Playback supplies recorded results and exceptions. It cannot reproduce
  mutation of arguments, private object state, global variables, files,
  databases, or other side effects. A consumer requiring those effects cannot
  use playback as a complete substitute for its provider.
- Observable sequences can verify stateful behavior without modeling the
  implementation state. Private before/after snapshots and state injection
  were rejected. External setup may precede Replay.
- Provider-to-consumer callbacks and free-function playback ordering remain
  undecided.
- Reconstructing typed return objects and exceptions in languages such as
  C++ needs further design.
- Fixed playback cannot reproduce changing random call streams or exact
  non-deterministic values; type-only checks were specified.
- Confirm the final `test_usage()` / `test_implementation()` names, `record()`
  persistence, and completeness handling before declaring a stable API.
- Pact is related prior art. An optional extension has been discussed,
  but no Pact adapter is specified or required here.

## RWF integration boundary

[Workflow in a Nutshell](Workflow_in_a_Nutshell.md#replay-tests) controls
registration in `.rwf/ci/tests-replay.json`, files in
`.rwf/ci/tests-replay/`, completion-time execution, and retirement when
replacement tests are added. Replay itself is independent of that lifecycle.
