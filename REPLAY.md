# Replay — Executable API Contracts

Status: API design specification. Open requirements are identified explicitly;
this document does not claim the engine has been implemented.

Scope: Replay's black-box API contract and execution semantics. [Workflow in a
Nutshell](Workflow_in_a_Nutshell.md) owns RWF's test catalogue, ticket lifecycle,
and merge rules.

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

The two operations verify opposite sides of the same API contract.

- `test_usage()`: Execute the recording's `source` code as the real consumer.
  Intercept its provider calls, check them against the recording, and supply
  the recorded outputs or exceptions.
  Check operation, parameters, instance-specific order, and that expected
  interactions have been consumed. The consumer's own test also checks its
  higher-level behavior.
- `test_implementation()`: Invoke the real provider using the recorded calls,
  without executing `source`. Check that it accepts the specified inputs and
  produces the specified outputs or exceptions. This checks the contract,
  not implementation state.

These are **two directions against the same recording**. For speculative
execution, the consumer can use playback before the provider exists. When
implemented, the provider verifies the same recording. RWF subsequently tests
consumer and provider together using the real implementation; isolated
verification of both sides does not replace integration.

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
- `source`: executable consumer-side code, as a string. It may contain
  multiple statements and make multiple API calls; it is not associated
  one-to-one with an interaction. It is used by `test_usage()`, not
  `test_implementation()`.

References use objects such as `{"var":"a"}`, rather than magic string
prefixes. The first use binds the reference; later uses check object identity.
A typed expectation uses `{"type":..., "value":...}`. Omitting `value`
checks only the type, rather than an exact non-deterministic result.

Example: an array contract exercised by a stack.

```jsonl
{"obj":"Array","fn":"__init__","pargs":[10],"ctor":{"var":"a"},"source":"s=Stack(10)\ns.push(3)\nassert s.peek()==3"}
{"obj":{"var":"a"},"fn":"set","pargs":[0,3]}
{"obj":{"var":"a"},"fn":"get","pargs":[0],"result":3}
```

`source` is a Python code block in this example; the test harness supplies
`Stack` and the execution context. One block causes three Array interactions.
During `test_usage()`, Replay executes it once and checks each intercepted
Array call against the recorded interactions, in order. The recording
controls which calls are expected, not the number of statements in `source`.
During `test_implementation()`, Replay calls the Array API directly and
ignores `source`. Neither operation requires access to the array's internals.

Loading JSONL must **not** execute its `source` entries. Executable source
must be run only as an explicit test operation in an authorized, trusted
execution context; recordings from untrusted sources must not be executed.


The agreed speculative design uses **one recording per object instance**,
not one shared order across all instances. Calls for one instance follow its
recording; independent instances can interleave their calls. Playback assumes
that the instances do not share unrecorded effects. A rule for free-function
recording scope remains open.

## Working Python interface

The Replay interface also includes:

- `Replay(function_map)`: map qualified function names to implementations.
- `load(file_or_jsonl)`: load a recording; reject unknown functions.
- `@replay`: wrapper for intercepted API methods.
- `implemented=True`: claim a function for implementation.
- `receive(fn, obj_or_free, name, *args, **kwargs)`: wrapper interception.
- `record()`: capture interactions; `save()` and persistence are unsettled.

## Errors, control flow, and completeness

- Python's built-in `NotImplementedError`: a claimed function's body is
  unfinished; verification fails.
- `Replay.VerificationError`: actual behavior contradicts a recorded
  expectation; verification fails.

The engine determines whether a function is claimed from `implemented=True`.
An unclaimed function interrupts verification without introducing a public
exception class. Its unvisited interactions remain **unverified**, and an
interrupted recording must not be reported as fully passed. The engine can
use private control flow to unwind nested calls without exposing that detail
in the public API. Ticket-specific RED/GREEN requirements and result
aggregation remain RWF responsibilities.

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
- When source code calls more than one recorded object instance, each call
  consumes the next expectation for its respective instance. A `source`
  block is never restricted to a single interaction. Any expected
  interactions left unconsumed at the end of usage testing are a failure.
- Define `record()` persistence and the result representation for interrupted
  verification before declaring the interface implementable.
- Pact is related prior art. An optional extension has been discussed,
  but no Pact adapter is specified or required here.

## RWF integration boundary

[Workflow in a Nutshell](Workflow_in_a_Nutshell.md#replay-tests) controls
registration in `.rwf/ci/tests-replay.json`, files in
`.rwf/ci/tests-replay/`, completion-time execution, and retirement when
replacement tests are added. Replay itself is independent of that lifecycle.
