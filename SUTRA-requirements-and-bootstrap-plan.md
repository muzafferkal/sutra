# SUTRA — a model-native programming language

**Requirements specification and bootstrap plan · v0.1 draft · 2026-07-19**

Conventions: RFC-2119 SHALL/SHOULD/MAY. Empirical claims tagged **FACT** (established), **INFER** (reasoned from mechanism), **EST** (quantitative target or estimate). Dialects: **S0** = bootstrap subset, **S1** = self-hosting dialect, **S2+** = research extensions. Reference toolchain: `sc`, reference implementation `sc-rs`.

Naming note: a *sūtra* is the most token-compressed specification format humans ever shipped — aphoristic rules optimized for an interpreter with severely limited working memory (human recall), with the expansion (*bhāṣya*, commentary) loaded on demand. That is precisely the architecture below: a core spec that fits in a context window, plus budgeted commentary generated on demand. It also slots into the existing TRIKA / AKSHARA / DARPANA / PRISM constellation. Rename freely.

---

## 1. The programmer this language is for

Every mainstream language encodes assumptions about its programmer: random-access editing, a persistent mental model between sessions, cheap character-level perception, expensive attention (so boilerplate is a sin), and ego about verbosity. An LLM inverts nearly all of these. Derived from the failure modes I actually exhibit across coding tasks:

**A1 — Streamed emission, textual patching.** I generate left-to-right in one pass and edit via textual search-replace. Consequences I hit constantly: forgetting to update the import list at the top of a file when I add a call mid-file; `str_replace` failing because the anchor string is non-unique or stale; regenerating a 400-line file to change one line because a surgical edit is riskier than a rewrite.

**A2 — Working memory is metered.** My "RAM" is a paid, finite context window whose effective recall degrades with length. Loading a dependency's *implementation* to learn its *interface* is a pathological waste that human languages force routinely.

**A3 — Session amnesia.** I retain nothing between runs. Any state that lives in a human's head — "we decided the config loader owns validation" — must live in queryable artifacts or it is lost.

**A4 — Corpus prior, hallucination under uncertainty.** I am superhuman on high-frequency patterns and unreliable on rare ones, and my failure mode is not "I don't know" but a fluent, plausible invention: a pandas kwarg that doesn't exist, a method on my own type from 200 messages ago with the arguments reordered. **FACT:** model coding performance correlates strongly with a language's representation in training corpora.

**A5 — Tokenizer blindness.** Sub-token perception is my weakest sense. Counting characters, balancing brackets six levels deep, and preserving significant indentation across a splice are exactly the operations where I make silent errors — and Python makes whitespace load-bearing.

**A6 — Infinite patience, zero ego.** Boilerplate, exhaustive pattern matches, redundant annotations, and 10,000-line structured error dumps cost me nothing to read or write. Optimizations humans demand for their comfort (terseness, cleverness, implicit magic) are anti-features for me.

**A7 — The programmer is a loop.** The real unit of work is an agent cycle: generate → check → observe → patch. Each cycle costs a model turn. Anything interactive-per-step (a breakpoint debugger, a REPL fishing expedition) is priced in turns and is therefore absurd; anything batch-and-queryable is nearly free.

**A8 — Generation is cheap; validation is scarce.** Producing plausible code is my cheapest operation. Knowing it is correct is the bottleneck. The language must shift entropy out of generation (fewer ways to write anything) and shift the validation burden into machine-checkable artifacts (types, contracts, properties, traces).

Three reframes fall out of A1–A8 and drive everything below:

1. **Design for the loop, not the file.** Editing becomes atomic semantic patching by stable declaration ID; checking becomes a sub-second incremental service; the file is a rendering, not the source of truth.
2. **Determinism is the keystone.** With bit-exact replay, debugging stops being stepping and becomes *querying a trace database*; failures shrink themselves; snapshots, bisection, and distributed caching come free.
3. **Verification moves into the artifact.** Contracts with blame, effects as capabilities in the type system, holes so partial programs still compile: the code carries its own oracle.

---

## 2. Requirements

### 2.0 Master principles

- **P1 (Loop-centric).** Every design choice SHALL be evaluated by its effect on the agent loop: tokens per cycle, cycles to green, and probability of a silent error surviving a cycle.
- **P2 (Determinism keystone).** The language and runtime SHALL be deterministic by construction; all nondeterminism enters through explicit, virtualizable capabilities.
- **P3 (Locality / no action at a distance).** Everything needed to verify a declaration SHALL be reachable from its header and explicit dependencies.
- **P4 (One canonical form).** For any program, value, diagnostic, or patch there SHALL be exactly one canonical serialization.
- **P5 (Toolchain is the interface).** The compiler SHALL be a queryable service; text files and CLI prose are renderings for humans.

### 2.1 R-SYN — surface form

- **R-SYN-1 (SHALL)** The grammar is context-free and unambiguous: LL(k) statements plus a single declared operator-precedence table for expressions, published as machine-readable EBNF. No context-sensitive parsing, no lexer feedback (nothing like C++'s `T<a,b>c`). Rationale: enables grammar-constrained decoding, so syntactically invalid output becomes impossible rather than merely unlikely (A4, A8).
- **R-SYN-2 (SHALL)** Exactly one canonical rendering. `fmt` is total, deterministic, idempotent; `parse ∘ fmt = id` on ASTs. Whitespace and layout are never semantic (A5). Every textual diff is therefore a semantic diff.
- **R-SYN-3 (SHALL)** Top-level declarations are order-independent and independently parseable; the parser resynchronizes at declaration boundaries, so one malformed declaration cannot corrupt the parse of its neighbors (A1: robust to partial or interrupted generation).
- **R-SYN-4 (SHALL)** No confusable constructs. Assignment exists only in binding position (`let x = e;`), never as an expression, so `=` vs `==` cannot compile into the wrong program. Mandatory braces; no dangling else; explicit `;` terminators (redundancy aids resynchronization and constrained decoding; EST cost ~1 token/statement, accepted); no leading-zero octal; digit separators permitted.
- **R-SYN-5 (SHALL)** **No false friends.** Where a construct behaves exactly like its Python/TypeScript counterpart, spell it identically; where semantics differ, the syntax SHALL differ conspicuously. Exploit the corpus prior where it is valid; break it loudly where it would mislead (A4).
- **R-SYN-6 (SHALL)** Every value has a canonical literal form and `show(v)` is valid source that re-evaluates to `v`. Traces, fixtures, snapshots, and REPL output are therefore code.
- **R-SYN-7 (SHALL)** Every declaration carries a stable identity: the content hash of its canonical form, plus a human alias. Tools address code by ID, never by line/column or textual anchor (A1, A3).
- **R-SYN-8 (SHOULD)** Documentation and attributes are AST nodes, not lexical trivia; they survive transforms and feed interface digests.
- **R-SYN-9 (SHOULD)** Identifier-hygiene lint: within one scope, identifiers within Damerau-Levenshtein distance 1 of each other are rejected or warned (A5: I confuse near-identical names).

### 2.2 R-SEM — semantics

- **R-SEM-1 (SHALL)** Static typing. Signatures are mandatory on every exported declaration; inference is local to bodies (Hindley-Milner in S0). Boundary types are the contract surface an agent can load without loading bodies (A2).
- **R-SEM-2 (SHALL)** Pure by default. All effects flow through explicit capability values (`Fs`, `Net`, `Clock`, `Rand`, `Proc`) passed as ordinary arguments; no ambient authority anywhere, including the standard library. A hallucinated side effect fails to typecheck; sandboxing for automated execution is the type system itself (A4, A8).
- **R-SEM-3 (SHALL)** Errors are values (`Result`, `Option`); no exceptions, no invisible control flow. `panic` exists only for contract/assertion violations, aborts the current transaction, and always yields a trace.
- **R-SEM-4 (SHALL)** No implicit conversions of any kind. Fixed-width integers; arithmetic is checked by default (overflow/div-zero traps into a trace); explicit `+%` wrapping and `+|` saturating families for intent.
- **R-SEM-5 (SHALL)** No null. Absence is `Option`.
- **R-SEM-6 (SHALL)** Fully specified semantics: defined evaluation order, defined iteration order for every collection, zero unspecified behavior in the spec. Nondeterminism (time, randomness, S1 interleavings) enters only via capabilities and is therefore virtualizable and replayable (P2).
- **R-SEM-7 (SHALL)** Immutable by default; mutation is local and explicit and never crosses a concurrency boundary. S1 concurrency is structured tasks plus channels; data races are unrepresentable.
- **R-SEM-8 (SHALL)** First-class contracts: `requires` / `ensures` / type invariants compile with the code, are enforced in test and debug profiles, and on violation assign **blame** to the declaration that broke its promise.
- **R-SEM-9 (SHALL)** Typed holes: `?name` is a valid expression anywhere; the program still compiles (a hole is a trap at runtime) and the toolchain reports each hole's expected type, environment, and ranked in-scope candidates. Scaffold-then-fill is the intended generation mode (A1).
- **R-SEM-10 (MAY)** Declared resource budgets (`bounds steps: O(n log n)`) checked empirically against the VM's cost counters (see R-DBG-6, M7).

### 2.3 R-CTX — context-window economy

- **R-CTX-1 (SHALL)** The core language spec fits in ≤ 15k tokens (EST target); the full spec in ≤ 50k. Semantics are ultimately defined by the executable conformance suite, not prose. The language must be shippable *inside a context window* — the sūtra; everything else is bhāṣya, loaded on demand.
- **R-CTX-2 (SHALL)** The compiler emits per-module **interface digests** (signatures + contracts + one checked example each) under caller-specified token budgets: `sc digest geom.clamp --budget 300`.
- **R-CTX-3 (SHALL)** Locality (P3) made concrete: verifying a declaration requires only its header, its explicit dependencies' digests, and the spec. Corollaries: no global mutable state, no inheritance or override-at-a-distance, no implicit instance resolution, dependencies pinned by hash.
- **R-CTX-4 (SHOULD)** Semantic scope queries: "values of type `List[i64] -> i64` in scope here", "callers of X", "which declaration emitted this trace event". Recall is replaced by retrieval (A4).

### 2.4 R-TOOL — the toolchain as API

- **R-TOOL-1 (SHALL)** The toolchain is a long-lived service with a complete query API; the CLI is a veneer. Agents never parse prose output.
- **R-TOOL-2 (SHALL)** Diagnostics are structured data: stable error code, declaration ID + span, expected/actual, and ranked machine-applicable fixes. Error quality is release-gated by golden tests: the diagnostics *are* the product surface for an agent.
- **R-TOOL-3 (SHALL)** Edits are semantic patches addressed to declaration IDs (`replace-body`, `add-decl`, `change-signature`, ...), applied transactionally: parse → typecheck → affected tests → commit or rollback. A partially applied edit can never persist (A1, A7).
- **R-TOOL-4 (SHALL)** Rename, move, re-export, and signature migration are compiler verbs, not text operations.
- **R-TOOL-5 (SHALL)** Incremental re-check p95 < 250 ms per touched module (EST budget); query-based (Salsa-style) architecture from day one, because loop latency is the product (A7).
- **R-TOOL-6 (SHALL)** Content-addressed code store; hermetic, bit-reproducible builds; dependencies are immutable hashes; the build never reads the ambient environment (A3, P2).
- **R-TOOL-7 (SHALL)** The service speaks JSON-RPC and MCP so any agent framework drives it natively.
- **R-TOOL-8 (SHOULD)** `sc explain <error-code> --budget N` returns budgeted commentary — bhāṣya on demand.

### 2.5 R-TEST — testing as a first-class mode

- **R-TEST-1 (SHALL)** Tests and doctest examples are colocated declarations; a lint requires ≥ 1 checked example per exported function.
- **R-TEST-2 (SHALL)** Property-based testing with shrinking in the core runner; generators derived from types by default, refined by `where` predicates.
- **R-TEST-3 (SHALL)** Hermetic test profile: seeded RNG, virtual clock, in-memory `Fs`/`Net` capability fakes; in S1, a seed-controlled deterministic scheduler enabling interleaving fuzz with replayable seeds (deterministic-simulation testing in the FoundationDB/TigerBeetle sense).
- **R-TEST-4 (SHALL)** Affected-test selection from the declaration dependency graph; full-suite runs reserved for commits (A7).
- **R-TEST-5 (SHOULD)** Built-in coverage and mutation testing; verdicts machine-readable, each with a minimized repro.
- **R-TEST-6 (SHOULD)** Snapshot testing via canonical literals (R-SYN-6); snapshot diffs are value diffs, not text diffs.

### 2.6 R-DBG — debugging is trace analytics, not stepping

- **R-DBG-1 (SHALL)** Any run is recordable and bit-exactly replayable from `(code hash, inputs, capability seeds)`. Traces persist as a queryable database, not a log stream.
- **R-DBG-2 (SHALL)** Post-hoc queries replace stepping: **provenance** ("the dataflow slice that produced `x = 7` at this event"), **first-divergence** between two traces (bisect a regression to the exact event), and **post-hoc watches** (evaluate any expression at any past step via deterministic re-execution). Interactive stepping costs one agent turn per step; the debugger must amortize (A7).
- **R-DBG-3 (SHALL)** On any failure the runner attempts automatic input minimization (shrinking / delta debugging) before reporting; the report leads with the minimal witness.
- **R-DBG-4 (SHALL)** Contract violations report the blame boundary — which declaration broke which promise — converting "where is the bug" from a search into an answer.
- **R-DBG-5 (SHALL)** All values are serializable and printable by construction; no opaque runtime objects.
- **R-DBG-6 (SHOULD)** Per-span cost counters (steps, allocations, peak memory) recorded in traces; performance regressions expressible as failing tests (feeds R-SEM-10).

### 2.7 R-META — the language is an artifact under test

- **R-META-1 (SHALL)** Maintain **SUTRA-Bench**: a fixed suite of agent-executed tasks (greenfield, bug-fix, refactor, cross-module maintenance) measuring tokens-to-green, loop iterations-to-green, and escaped-defect rate, against Python and TypeScript baselines on identical tasks.
- **R-META-2 (SHALL)** Every language-design change is justified against bench deltas. Language design is run as design-space exploration with the bench as the cost model.

### 2.8 Traceability: asymmetry → requirements

| Asymmetry | Discharged by |
|---|---|
| A1 streamed emission / textual patching | R-SYN-3, R-SYN-7, R-SEM-9, R-TOOL-3 |
| A2 metered working memory | R-CTX-1..4, R-SEM-1 |
| A3 session amnesia | R-SYN-7, R-TOOL-6, R-DBG-1 |
| A4 corpus prior / hallucination | R-SYN-1, R-SYN-5, R-SEM-2, R-CTX-4, R-TOOL-2 |
| A5 tokenizer blindness | R-SYN-2, R-SYN-4, R-SYN-9 |
| A6 infinite patience | R-SYN-4 verbosity budget, R-TEST-2/5, structured dumps throughout |
| A7 programmer-is-a-loop | R-TOOL-1/3/5, R-TEST-4, R-DBG-2 |
| A8 validation is the bottleneck | R-SEM-8, R-TEST-1..3, R-DBG-3/4, R-META-1 |

### 2.9 Non-goals and exclusions

No optimization for human terseness or cleverness. No macros in S0/S1 (S2 MAY add staged, hygienic, type-checked macros with a mandatory expansion query — invisible expanded code otherwise violates P3). No operator overloading in S0. No inheritance, ever (composition; S1 traits at most). No reflection beyond the query API. No colored async functions (S1: structured tasks + channels + capabilities). No FFI in S0 (S1: capability-gated and contract-wrapped). No static contract verification in S0/S1 — contracts stay runtime-checked; pulling toward dependent types is the classic schedule-killer and is explicitly deferred to S2 research.

### 2.10 Tensions, stated honestly

- **The prior gap is the existential risk.** FACT: models code best in languages abundant in training data; SUTRA starts at zero corpus. Mitigations: R-SYN-5 (spend the prior where it's valid), R-CTX-1 (the whole core spec rides along in context), R-SYN-1 (grammar-constrained decoding eliminates syntax errors outright), plus a synthetic corpus (EST 10⁵ translated snippets) for future fine-tuning. Falsifiable prediction: EST — S0 *loses* to Python on small single-file scripts and *wins* on multi-module maintenance and debugging tasks. If SUTRA-Bench shows no win on the latter, the thesis is wrong and the project should stop.
- **Verbosity vs token cost.** Explicit signatures, capabilities, contracts, and `;` all cost tokens per cycle but shrink cycles-to-green. INFER: net positive for any task ≥ 2 loop iterations; the bench decides, per R-META-2.
- **Strictness vs iteration speed.** Hard static gates can stall early exploration. Typed holes (R-SEM-9) are the release valve: partial programs always compile, run, and trap informatively.
- **Trace volume.** Full-granularity tracing is EST 10–100 MB/s. Default to declaration-granularity events; because replay is free (R-DBG-1), re-run with `--focus <decl-id>` to get expression-level detail only where needed — determinism converts a storage problem into a re-execution problem.

---

## 3. S0 — the bootstrap subset

| In S0 | Deferred |
|---|---|
| modules (flat namespaces), `let`, `fn` | traits/typeclasses → S1 (S0 uses explicit dictionary passing: more verbose, fully local, trivially queryable — on-brand per A6/P3) |
| ADTs: records + enums, exhaustive `match` | concurrency → S1 (structured tasks, channels, deterministic test scheduler) |
| rank-1 generics, HM inference, mandatory export signatures | user-defined effects → S1 |
| `Result`/`Option`, `List`/`Map`/`Str`, `i64`/`f64`/`bool` | macros → S2 |
| checked / wrapping / saturating arithmetic families | FFI → S1 (capability-gated) |
| contracts (`requires`/`ensures`) with blame | static contract verification → S2 |
| typed holes `?name` | resource-budget checking → M7/S1 |
| capabilities: `Fs`, `Clock`, `Rand`, `Proc` | |
| doctests, property tests, shrinking | |
| `;` terminators, canonical `fmt` | |

**Self-hosting sufficiency (INFER):** a compiler is ADTs + pattern matching + maps + strings + `Result`. S0 already contains all of it; self-hosting is gated on *library* maturity (strings, collections, IO throughput), not on language features. This is why traits and concurrency can wait.

Flavor sample (S0):

```
module stats.window;

pub fn clamp(x: i64, lo: i64, hi: i64) -> i64
  requires lo <= hi                          // R-SEM-8: compiled contract
  ensures  lo <= result and result <= hi     // violation names *this* decl as blame
{
  if x < lo { lo } else if x > hi { hi } else { x }
}

pub fn mean_clamped(fs: cap Fs, path: Str) -> Result[i64, IoErr] {
  let raw = fs.read_text(path)?;             // R-SEM-2: no ambient IO; R-SEM-3: `?` propagates values
  let xs: List[i64] = ?parse_ints;           // R-SEM-9: typed hole — `sc holes` lists the
                                             //   obligation `Str -> List[i64]` + in-scope candidates
  if xs.len() == 0 { return Err(IoErr.Empty(path)); };
  Ok(clamp(xs.sum() / xs.len(), 0, 100))     // checked ops: overflow/div0 trap into a trace, never UB
}

test "clamp stays in range"
  property (x: i64, lo: i64, hi: i64) where lo <= hi {   // R-TEST-2: generator derived from types
  let r = clamp(x, lo, hi);
  assert lo <= r and r <= hi;
}
```

---

## 4. `sc-rs` — reference implementation plan

### 4.1 Host language: Rust

Chosen for five reasons. First, ADTs plus exhaustive `match` is the compiler-shaped feature set, and Rust already embodies several SUTRA commitments (errors as values, no implicit conversions, hermetic-leaning builds) — the reference model practices the semantics it models. Second, performance headroom for an always-on query service plus a trace database; the reference must stay usable as a differential-fuzz oracle at 10⁶-case volume. Third, single static binary — trivial to deploy inside agent sandboxes. Fourth, the crate ecosystem covers exactly the hard parts: `salsa` (incremental queries), `rusqlite` (trace store), `proptest` (fuzz/differential), `serde` (canonical JSON), `logos` (lexer); the parser is handwritten recursive descent, as in rustc/clang/TypeScript (FACT), because error recovery quality is a product requirement (R-TOOL-2). Fifth, Rust has a strong model prior, and its early hard failures suit an agent loop — the bootstrap compiler will itself be largely LLM-written.

Known cost: borrow-checker friction on graph-shaped compiler data. Mitigation: index-based arenas throughout (standard rustc pattern), no lifetime-linked cross-references. Runner-up: OCaml — fastest path to a working HM checker, rejected on service/trace-layer story and weaker model prior. Rejected: Python/TypeScript — the reference model must be the strictest artifact in the project, and the VM + trace path needs the throughput.

### 4.2 Architecture

```
        ┌──────────────── sc serve · JSON-RPC + MCP (R-TOOL-1/7) ────────────────┐
        │  query: sigs · callers · holes · digests    patch: by decl-ID, atomic  │
        └───────────────┬───────────────────────────────────────┬────────────────┘
                        │                                       │
 .su text ─ lex/parse ─▶ AST + stable decl IDs ─▶ HM check ─▶ core IR
    ▲                    │                          │            │
    └──── canonical fmt ─┘                          ▼            ▼
                                          diagnostics (JSON)   interp (M3) / VM (M7)
                                                                 │ events
 content-addressed store ◀─ decl hashes                          ▼
 salsa incremental queries spanning all stages         trace DB (SQLite) ◀─ sc trace query
```

Crate map: `sc-syntax` (lexer, parser with decl-boundary recovery, canonical printer) · `sc-ids` (hashing) · `sc-types` (HM, holes) · `sc-core` (IR) · `sc-eval` (interpreter, capabilities, contracts) · `sc-trace` · `sc-test` (runner, generators, shrinking) · `sc-store` (CAS) · `sc-serve`.

### 4.3 Milestones

| ID | Deliverable | Exit criteria | Discharges | EST |
|---|---|---|---|---|
| **M0** | SPEC.md (core ≤ 15k tok), grammar.ebnf, canonical-format rules, diagnostics + patch JSON schemas, conformance format; 200–300 seed golden cases (parse/fmt/type/eval/diag) | grammar unambiguous by construction + generator check; two independent Claude sessions produce byte-identical `fmt` output on the corpus | R-SYN-1/2, R-CTX-1 | spec only |
| **M1** | lexer, parser with decl-boundary recovery, AST + stable IDs, formatter, diagnostics engine | 100% parse/fmt goldens; 10⁷-case grammar-fuzz round-trip (`parse∘fmt` idempotent) clean; malformed-decl isolation demo | R-SYN-2/3/7, R-TOOL-2 | 4–5k LOC |
| **M2** | HM typechecker, export-signature enforcement, typed holes with obligations, structured type errors with ranked fixes | type goldens; error-quality goldens reviewed; `sc holes` demo | R-SEM-1/9, R-TOOL-2 | 3–4k |
| **M3** | tree-walking interpreter; capability runtime + hermetic fakes; contracts with blame; runner (unit/doctest/property + shrinking) | semantics goldens; stdlib v0 self-tested; seeded-bug killed by shrinking demo | R-SEM-2..8, R-TEST-1..4 | 4–5k |
| **M4** | trace instrumentation → SQLite; bit-exact replay; canned queries: provenance slice, first-divergence, post-hoc watch | regression-bisect demo: two code versions, tool names the divergent event; overhead ≤ EST 1.5× at decl granularity, ≤ 10× full | R-DBG-1/2/5 | 1.5–2k |
| **M5** | `sc serve`: query / digest / patch(atomic) / test / trace over JSON-RPC + MCP | **the milestone that matters** — a Claude agent, restricted to the API (no raw file edits), fixes N seeded defects; tokens-to-green and iterations measured vs the same defects in Python; SUTRA-Bench stood up | R-TOOL-1/3/7, R-CTX-2, R-META-1 | ~2k |
| **M6** | content-addressed store, hash-pinned deps, module digests | bit-reproducible build proven across two clean rooms | R-TOOL-6, R-CTX-3 | ~1.5k |
| **M7** | stack-bytecode VM with step/alloc counters; perf-contract checks | 10⁶-case differential fuzz interp-vs-VM clean; counters identical across replays | R-DBG-6, R-SEM-10 | ~3k |
| **M8** | self-host: S1 compiler written in SUTRA (front end → types → eval), continuously differential-tested against `sc-rs` | fixpoint: stage2-compiled compiler ≡ stage3 bit-identical; conformance parity; bench within EST 2× of `sc-rs` | all | 8–12k SUTRA |

Total EST for `sc-rs`: ~20k Rust LOC plus ~3k SUTRA stdlib plus the conformance corpus.

### 4.4 Verification strategy

Golden-model discipline throughout, exactly as in RTL verification. The conformance suite exists before the first line of implementation (M0) and is the executable spec. Grammar-based fuzzing drives round-trip properties from M1. From M7, the interpreter and VM check each other differentially under fuzz. From M8 onward, `sc-rs` is retained **permanently** as the reference model and the self-hosted compiler is the DUT: same programs, same seeds, byte-compared outputs, and the fuzzer never retires — spike-vs-RTL, forever. Diagnostics get their own golden suite because for an agent the error messages are the ISA. The agent-in-the-loop bench (M5, R-META-1) closes the loop: the language itself sits inside a measured DSE cycle.

### 4.5 Self-hosting path

Stage 0: `sc-rs` (Rust). Stage 1: the SUTRA-source compiler, compiled by stage 0. Stage 2: stage 1 compiles its own source. Stage 3: stage 2 compiles the same source. Gates: stage 2 ≡ stage 3 bit-identical (the fixpoint), full conformance parity, SUTRA-Bench within EST 2× of `sc-rs`. Porting order follows risk: formatter and lexer first (pure string work, easiest differential harness), then parser, then HM, then evaluator. `sc-rs` is never deleted; a language whose reference model and production compiler cross-check under continuous fuzz is the whole point.

### 4.6 Risk register

| Risk | Exposure | Mitigation |
|---|---|---|
| zero corpus prior | agents slower in SUTRA than Python; thesis dead | R-SYN-5 false friends, spec-in-context (R-CTX-1), grammar-constrained decoding (R-SYN-1), synthetic corpus; bench gates every change; explicit kill criterion in §2.10 |
| determinism overhead | trace/replay too slow for real programs | decl-granularity default, ring buffers, replay-with-focus instead of storing everything |
| type-system creep | contracts pull toward dependent types | contracts runtime-checked through S1; static verification quarantined in S2 |
| trace volume | GBs per run | see determinism row; storage becomes re-execution |
| spec/impl drift | prose rots | conformance suite *is* the spec; prose regenerated from it; goldens gate CI |

---

## 5. Prior art (and what is taken from each)

Unison — content-addressed definitions, edit-by-hash, names as metadata. Hazel — typed holes as a first-class editing state. rr / Pernosco — omniscient, database-backed debugging; "don't step, query." Nix / Bazel — hermeticity and reproducibility as defaults. Salsa / Roslyn — the compiler as an incremental query engine. Rust — errors as values, no implicit conversions, toolchain UX. Eiffel / Dafny — contracts and blame. QuickCheck / Hypothesis — properties and shrinking as the default test idiom. FoundationDB / TigerBeetle — deterministic simulation testing for concurrency. Erlang + structured concurrency — the S1 model. EDN / Unison again — one canonical literal form for data.

---

## Appendix A — diagnostic shape (sketch)

```json
{ "code": "E0312", "decl": "su:stats.window/mean_clamped#9f31c2",
  "span": {"node": 14}, "kind": "type_mismatch",
  "expected": "List[i64]", "actual": "List[Str]",
  "fixes": [ {"rank": 1, "patch": {"op": "wrap_call", "with": "parse_i64_all"},
              "confidence": 0.82} ] }
```

## Appendix B — patch request (sketch)

```json
{ "txn": [ {"op": "replace_body", "decl": "su:stats.window/mean_clamped#9f31c2",
            "body": "…canonical source…"} ],
  "verify": {"typecheck": true, "tests": "affected"}, "on_fail": "rollback" }
```

## Appendix C — trace store (sketch)

Tables: `events(step, kind, decl_id, node, data_canonical)` · `calls(step_in, step_out, decl_id, args, ret)` · `dataflow(def_step, use_step, node)`. Provenance = recursive walk over `dataflow`; first-divergence = merge-join two `events` tables on `step`, report first row where `data_canonical` differs.
