# Replay — Executable API Contracts

Status: design specification, not an implemented engine. Unresolved
requirements appear under Open questions.

Scope: Replay owns black-box API interaction recording, playback and
verification. [Workflow in a Nutshell](Workflow_in_a_Nutshell.md) owns RWF's
test catalogue, ticket lifecycle and integration rules.

## Purpose

Replay checks interactions at a callable API boundary: functions, object
methods, libraries, services or other APIs. It verifies observable calls,
arguments, results, exceptions, object identity and ordering. It never
inspects or sets private implementation state.

A recording can be defined before implementation or captured from an
existing API for migration and regression testing. Recorded behaviour
is not automatically a correct contract and must be reviewed.

## Independent verification sides

A **consumer** uses an API; a **provider** implements it. Each side is
built and run independently against the same recording:

- `test_usage()`: run real consumer code with Replay substituting the
  recorded responses for dependency calls. Verify the intercepted function,
  receiver, parameters and required order. Verify at the end that all
  recorded interactions were consumed. Unexpected, mismatched or missing
  interactions are FAIL. The consumer's own test checks its higher-level
  behaviour.
- `test_implementation()`: run a harness that invokes the real provider
  with the recorded calls, comparing actual returns and exceptions with
  the recording. It does not build or run the consumer.

These independent checks support speculative work before a dependency is
implemented. Passing both does not replace subsequent integration tests
that run the consumer and real provider together.

## JSONL recording format

A recording file contains **one test configuration record** followed by
**one ordered sequence of interactions for one API instance**. Each
record is one JSON object on its own line. No test configuration fields
belong to an interaction, including the constructor.

The first record contains the two execution configurations:

- `usage`: the usage-side configuration.
- `implementation`: the provider-side configuration.
- Each configuration has optional `build` and required `run` commands.
  The two sides do not build or run one another. Replay does not decide
  whether compiled outputs are up to date; the configured build tool does.

Each subsequent record describes one API interaction:

- `fn`: required function identifier, validated against known API
  functions when loading.
- `obj`: receiver; omitted for free functions, a class name for
  construction, or a bound object reference for an instance call.
- `pargs` and `nargs`: positional and named arguments.
- `result`: expected returned value; omission means `None` in Python.
- `exception`: expected exception, identified by name.
- `ctor`: binds the newly constructed instance to a variable.

References use objects such as `{"var":"a"}`, not magic string prefixes.
The first reference binds the instance; later references check identity.
A typed expectation such as `{"type":"int","value":3}` checks type and
value. Omitting `value` checks the type alone when a result value varies.

Example: a Stack consumer exercising an Array API:

```jsonl
{"usage":{"run":"python -m tests.test_stack_replay"},"implementation":{"run":"python -m tests.test_array_replay"}}
{"obj":"Array","fn":"__init__","pargs":[10],"ctor":{"var":"a"}}
{"obj":{"var":"a"},"fn":"set","pargs":[0,3]}
{"obj":{"var":"a"},"fn":"get","pargs":[0],"result":3}
```

These commands are illustrative. The usage harness drives Stack and
verifies its Array calls through playback; the implementation harness
directly tests the real Array against the same interactions.

For compiled languages the first record can use independent build and
run commands, such as:

```json
{
  "usage": {
    "build": "make replay-usage",
    "run": "./build/replay-usage"
  },
  "implementation": {
    "build": "make replay-implementation",
    "run": "./build/replay-implementation"
  }
}
```

Direct compiler commands, Make, CMake or project-specific helpers are
equally valid. The example does not require these named build targets to
exist in RepoWorkflow.

For now, **one recording file covers one API instance**, not several.
Its constructor and subsequent calls refer to that instance in order.
Coordinating a test across several separately recorded instances remains
an open question. Free-function recording scope is also open.

## Build and run protocol

The Replay controller selects only the requested side, executes its
optional `build`, then executes `run` if the build succeeds. The
language-specific Replay adapter performs verification inside that
process; per-call interprocess RPC is not required.

Both `build` and `run` inherit:

- `REPLAY_RECORDING`: absolute path of the selected JSONL recording.
- `REPLAY_RESULT`: absolute path for the invocation's JSON result.

The controller allocates a fresh result path for each invocation,
captures stdout/stderr and process exit codes, and rejects stale reports.
A successful build must not leave a terminal verification result that
could be mistaken for the run's result.

A build helper can catch compilation or linking failure, write an
`INCOMPLETE` result and return a nonzero exit status. A run helper can
do the same for a script parsing error. The controller need not guess
these causes from the exit code.

The controller accepts PASS only when `run` exits with status zero and
its validated result reports complete PASS. Other reported outcomes
require nonzero exit status. If a command fails without a valid result,
the controller reports ERROR with its exit status and captured
diagnostics. It must not infer a more specific cause without evidence.

Loading a recording does not execute its commands. Configured commands
are executable content and must only be run from trusted recordings in
an authorised execution environment.

## Result protocol

`REPLAY_RESULT` contains a JSON object with one of four statuses:

| Status | Definition |
| --- | --- |
| `PASS` | All required recorded interactions were verified. |
| `FAIL` | Contract mismatch, missing/extra interaction or unclaimed function. |
| `INCOMPLETE` | Code could not be compiled, linked or parsed sufficiently to test. |
| `ERROR` | Invalid recording, harness failure or unclassified execution error. |

The result contains:

- `status`: one of the four statuses above.
- `verified`: number of successfully checked interactions.
- `expected_interactions`: total interaction count, excluding the
  configuration record.
- `reason` and `message`: machine-readable failure category and
  explanatory text for non-PASS outcomes.
- `interaction`: 1-based interaction number when the failure is
  attributable to a recorded interaction.
- `expected` and `actual`: relevant expected and observed call/result
  details, when available.
- `stack`: available stack frames with `file`, `line`, `column`
  and `function` fields for navigating to the offending code.

A FAIL should try to identify the first useful consumer or provider
source frame rather than only a Replay internal frame. Keep the complete
available stack for debugging. If a location cannot be determined, do
not invent one.

Example argument mismatch:

```json
{
  "status": "FAIL",
  "verified": 1,
  "expected_interactions": 3,
  "interaction": 2,
  "reason": "argument_mismatch",
  "message": "Array.set expected (0, 3), got (0, 4)",
  "expected": {"fn": "set", "pargs": [0, 3]},
  "actual": {"fn": "set", "pargs": [0, 4]},
  "stack": [
    {"file": "src/stack.cpp", "line": 42, "column": 5, "function": "Stack::push"}
  ]
}
```

A missing, malformed, stale or inconsistent result can never be
accepted as PASS. A test that skips expected calls is FAIL even if its
process exits zero. The controller validates the result and exit status.

## Python interface and unclaimed functions

The Python interface includes:

- `Replay(function_map)`: maps qualified names to implementations.
- `load(file_or_jsonl)`: loads and validates a recording.
- `@replay`: intercepts API functions.
- `@replay(implemented=True)`: marks a function as claimed.
- `receive(fn, obj_or_free, name, *args, **kwargs)`: receives calls
  from the interception wrapper.
- `record()`: captures interactions; persistence is not yet specified.

Python's built-in `NotImplementedError` means a claimed function body
is unfinished: FAIL. `Replay.VerificationError` means observed behaviour
contradicts a recorded expectation: FAIL. An unclaimed function also
produces FAIL, without a public `Replay.UnclaimedFunction` exception.

For implementation verification, calls driven by the harness consume
recorded entries; nested calls between claimed functions run normally
and do not consume additional surface-level records. Unclaimed nested
calls fail. During usage playback, an intercepted dependency call
consumes its next expected interaction at any call depth.

## Behavioural boundaries

- Replay never snapshots, injects or writes private implementation state.
  A harness is responsible for external test setup.
- Playback supplies recorded returns and exceptions, not mutations of
  arguments, globals, files, databases or private object state. A consumer
  that depends on such side effects cannot use playback as a complete
  substitute for its provider.
- Fixed recordings require stable call sequences; type-only expectations
  can check nondeterministic values without asserting exact values.

## Open questions

- How free functions are recorded under the single-instance rule.
- How several independent instance recordings are coordinated when one
  consumer needs multiple objects.
- Callbacks and concurrency/thread-order semantics.
- Typed return/exception construction in languages such as C++.
- `record()` persistence and `save()` semantics.
- Working directory and shell/quoting conventions for build/run commands.

## RWF integration boundary

[Workflow in a Nutshell](Workflow_in_a_Nutshell.md#replay-tests) controls
registration in `.rwf/ci/tests-replay.json`, files in
`.rwf/ci/tests-replay/`, completion-time execution and retirement when
replacement tests are added. Replay remains independent of that lifecycle.
