# NIF fuzz-testing plan

Status: proposed. This plan is based on source review; the baseline builds and
test runs below have not yet been performed.

## Objective

Extend the existing fuzzing and property-testing setup to detect memory errors,
invalid input handling, resource leaks, incorrect receive accounting, and
callback/lifecycle races in the NIF code. Prioritize allocation failures,
receive-buffer handling, and resource lifetime bugs.

Use deterministic native fuzz targets for parsing and bounded operation
sequences, and real BEAM tests for Erlang term ownership, resource destruction,
garbage collection, and concurrency. Exercise production code rather than
duplicating its implementation in harnesses.

## Existing coverage and gaps

- [fuzz_cred_config.c](../test/fuzz/fuzz_cred_config.c) exercises credentials,
  ALPN, and settings. Inputs mostly use expected term types, cover only three
  settings, and cap ALPN strings at 32 bytes.
- [nif_shim.c](../test/fuzz/nif_shim.c) simplifies important behavior: iolist
  inspection only accepts binaries, resource lookup always fails, and mutex
  operations do nothing. It cannot currently validate resource lifetime or
  concurrency.
- [PropEr NIF tests](../test/prop_quicer_nif.erl), connection models, the
  [stream model](../test/prop_stateful_stream.erl), and Common Test suites
  already exercise real connections. The stream model excludes connection
  closure from its commands and accepts most results through a catch-all
  postcondition.
- [Snabbkaffe tests](../test/quicer_snb_SUITE.erl) already provide trace-based
  assertions and synchronization for callback/owner handoff scenarios.
- [PR fuzzing](../.github/workflows/cflite-pr.yml) and
  [nightly fuzzing](../.github/workflows/cflite-batch.yml) are configured for
  ASan and UBSan. Persistent corpus storage is not configured in those
  workflows. The [runtime sanitizer workflow](../.github/workflows/asan.yml)
  is manually triggered.

## Implementation sequence

Deliver the following as six incremental changes. Connect new targets to the
existing local and CI builds as they land; the final step completes corpus
management and broader scheduling.

### 1. Establish a baseline and validate the shim

- Build and replay the existing corpus under ASan and UBSan. Record compiler,
  OTP, MsQuic, build flags, sanitizer configuration, and replay commands.
- Measure coverage specifically for `c_src/`, separately from the shim and
  MsQuic. Record functions and branches reached, not just execution counts.
- Add a small conformance suite comparing shim behavior with the real NIF API:
  strings, proper/improper lists, nested iolists, integer ranges, and binary
  ownership. Use a small test NIF where necessary to observe API behavior.
- Keep unsupported shim operations explicit. Distinguish harness capacity
  limits from product defects, and bound generated terms to avoid accidental
  arena exhaustion.
- Maintain a coverage matrix mapping exported NIF functions to parser,
  runtime, and lifecycle tests, including untested paths.

The real `enif_inspect_iolist_as_binary` accepts iolists, unlike the current
shim implementation. Use the [Erlang NIF API documentation][erl-nif-iolist]
and the supported OTP versions as the conformance reference.

Completion criterion: reproducible baseline reports, conformance checks for
the shim operations used by fuzz targets, and documented limits on what each
harness proves.

### 2. Expand focused, deterministic fuzz targets

Split the combined harness where separate targets improve coverage and
diagnosis. Use a bounded term grammar that generates both valid and invalid
inputs, including wrong top-level types. Seed successful paths so mutations
reach beyond initial validation.

| Target | Inputs and assertions |
| --- | --- |
| Credentials and verification | Wrong types, missing/conflicting fields, empty values, embedded NULs, client/server flag combinations, cleanup after rejection |
| ALPN | Improper lists, malformed elements, empty entries, lengths around 255/256, partial-allocation cleanup |
| Transport settings | Every parsed field; negative values, integer-width boundaries, overflow, invalid types; verify decoded values and `IsSet` flags |
| Address and string parsing | `parse_listen_on`, `str_from_map`, malformed addresses, port boundaries, empty/oversized strings |
| Receive mode | Sequences through `set_owner_recv_mode`: passive/active/once, negative adjustments, zero, `INT16_MIN/MAX`, overflow rejection |

Keep targets deterministic and reset per-input state, following
[libFuzzer guidance][libfuzzer]. Preserve the existing credential target's
coverage when splitting it. Add targets to both
[the fuzz CMake configuration](../test/fuzz/CMakeLists.txt) and
[the ClusterFuzzLite build script](../.clusterfuzzlite/build.sh), with seeds
and appropriate input limits.

Do not assume that calling resource-dependent entry points through the current
shim exercises their parsing: resource lookup will reject the call first.
Exercise those paths in the real BEAM, or extract small helpers shared by
production and test code when justified.

Completion criterion: each target exercises success, rejection, and relevant
cleanup branches, with semantic assertions beyond "did not crash."

### 3. Add deterministic failure injection

Recent fixes involve allocation cleanup and mutex ownership. Add test-only
controls to fail the Nth allocation within a scoped operation and selected
MsQuic API calls.

- Cover listener, connection, and stream creation; credential setup; send
  contexts; datagrams; and receive segments.
- Start from successful scenarios and systematically fail each reachable
  allocation or selected API call, including partial initialization and failed
  asynchronous-operation submission.
- Assert balanced references, released buffers, correct errors, and usable
  state after failure. Verify mutex ownership on error exits with appropriate
  runtime/debug checks.
- Track production allocations independently of automatic shim cleanup, so
  resetting the harness cannot hide leaks.
- Keep injection scoped and deterministic, with separate harness bookkeeping
  allocations. Compile the controls out of production builds.

Completion criterion: targeted error paths execute reliably and have explicit
cleanup assertions, rather than depending on naturally occurring memory
pressure or network failures.

### 4. Fuzz receive-buffer and queue sequences

Exercise the production receive-chain and queue code using bounded command
sequences: append, partially consume, consume across buffers, switch receive
mode, enqueue/dequeue signals, and destroy.

- Compare results against simple byte-stream and FIFO reference models.
- Assert byte-for-byte delivery, ordering, remaining-byte accounting, correct
  receive-completion accounting, and cleanup.
- Vary fragmentation, segment counts, zero-length/FIN cases permitted by the
  callback contract, and operation ordering.
- Construct callback events that respect MsQuic's documented contracts.
  Arbitrary invalid pointers or impossible buffer layouts would mostly test
  the harness.
- Use a narrow fake MsQuic boundary where needed to record completion calls
  and control return values; retain real BEAM coverage for actual lifetimes.

Completion criterion: operation sequences and buffer fragmentation vary while
the byte, accounting, ordering, and ownership invariants remain satisfied.

### 5. Strengthen fuzzing inside the real BEAM

Extend the existing PropEr models and Common Test suites rather than creating
a separate runtime testing framework.

- Generate retained closed handles, wrong resource types, nested iolists,
  datagrams, connection closure during stream activity, owner transfer/death,
  and garbage collection while operations are pending.
- Replace permissive postconditions with explicit allowed outcomes. Model
  asynchronous outcomes without accepting arbitrary errors or timeouts.
- Audit fixture setup and cleanup. For example,
  `prop_robust_open_connection_1` currently passes the registration handle to
  connection shutdown rather than the connection returned by `open_connection`.
- Run bounded batches in disposable BEAM processes with external timeouts.
  Save generated commands before execution so a native crash does not lose
  its reproducer. Persist symbolic handles and recreate resources on replay.
- Save seeds, command histories, build metadata, sanitizer reports, and traces.
  Shrink failures through replay in fresh processes; a random seed alone does
  not reproduce thread scheduling.
- Extend existing Snabbkaffe synchronization to force callback/close/handoff
  interleavings and turn discovered races into deterministic regression tests.
- Add a separate TSan feasibility job after validating compatibility with the
  runtime and dependencies. Treat it as complementary to ASan and explicit
  trace assertions, not as proof that all interleavings are safe.

A native crash can terminate the entire VM, so Erlang process isolation alone
is insufficient; see the [Erlang NIF documentation][erl-nif].

Completion criterion: failures preserve replayable inputs and useful traces;
lifecycle tests check delivery, cleanup, and termination as well as crashes.

### 6. Make replay and corpus growth continuous

| Cadence | Proposed coverage |
| --- | --- |
| Every relevant PR | Replay all regression inputs; retain the existing 600-second fuzz budget per sanitizer, distributed across targets; bounded runtime sanitizer tests |
| Nightly | Retain the 3,600-second fuzz budget per sanitizer, distribute it across targets, run longer stateful tests, save corpus and coverage |
| Weekly | Corpus minimization, longer race tests, supported OTP/architecture coverage |

- Configure persistent corpus storage and pruning using the existing
  [ClusterFuzzLite integration][clusterfuzzlite]. Keep curated regression inputs
  in the repository and retain discovered coverage inputs across runs.
- Expand workflow path filters to include the workflow files and MsQuic
  version/build changes that can affect the harnesses.
- Publish coverage for production `c_src/` code and report reached failure paths
  and lifecycle transitions. Set coverage expectations from the measured
  baseline and explicitly account for unreachable or platform-specific paths.
- Preserve minimized inputs, sanitizer output, traces, and exact replay commands
  as failure artifacts. Fail jobs on crashes, sanitizer findings, invariant
  violations, and reproducible hangs.
- Turn every confirmed finding into a minimized reproducer and an appropriate
  permanent C or Erlang regression test. Classify harness defects separately
  and add conformance checks for them.
- Update [FUZZING.md](../test/fuzz/FUZZING.md) with build, replay, minimization,
  failure-injection, and runtime-test instructions as capabilities land.

Completion criterion: PRs replay known regressions, nightly runs preserve and
grow useful corpora, and failures can be reproduced locally from their saved
artifacts.

## First implementation milestone

Complete baseline/shim validation, expanded ALPN/settings/receive-mode targets,
and initial allocation-failure regressions. Wire these into the existing
sanitizer and fuzz workflows before expanding into receive-chain and lifecycle
testing.

[libfuzzer]: https://llvm.org/docs/LibFuzzer.html
[erl-nif]: https://www.erlang.org/doc/apps/erts/erl_nif.html#description
[erl-nif-iolist]: https://www.erlang.org/doc/apps/erts/erl_nif.html#enif_inspect_iolist_as_binary
[clusterfuzzlite]: https://google.github.io/clusterfuzzlite/running-clusterfuzzlite/github-actions/
