# SUTRA

**A model-native programming language.** Designed for the programmer LLMs actually are, not the one C++ assumes. Requirements-first: nothing in this repository exists unless it discharges a line item in the founding document.

**Status:** pre-M0 · spec drafting · 2026-07-19 · License: TBD (see below)

```
   generate ──▶ check ──▶ observe ──▶ patch ──▶ (loop)
   product metrics: tokens/cycle · cycles-to-green · escaped defects
```

SUTRA starts from eight asymmetries between an LLM and a human programmer (streamed emission, metered context, session amnesia, hallucination under uncertainty, tokenizer blindness, infinite patience, programmer-as-loop, validation-as-bottleneck) and derives three reframes: **design for the loop, not the file** (code addressed by content-hashed declaration IDs, edits as atomic semantic patches); **determinism as keystone** (debugging is querying a trace database — provenance, first-divergence, post-hoc watches — never stepping); **verification in the artifact** (contracts with blame, effects as capability values so hallucinated side effects fail to typecheck, typed holes so partial programs always compile). The name is the architecture: a *sūtra* is a token-budgeted spec for a memory-limited interpreter; the commentary (*bhāṣya*) loads on demand. This README is the repo's sūtra — everything below it is bhāṣya.

---

## Read this first

1. **[`docs/requirements-and-bootstrap-plan.md`](docs/requirements-and-bootstrap-plan.md)** — the founding document. Asymmetries A1–A8 → requirements R-\* → S0 subset → `sc-rs` plan → milestones M0–M8 → risk register. EST ~7k tokens; load it whole.
2. `spec/SPEC.md` — (M0, planned) the normative core, budget ≤ 15k tokens (R-CTX-1).
3. `conformance/` — (M0, planned) the executable spec. When prose and goldens disagree, goldens win.

## Repository map

| Path | Contents | Gate | Status |
|---|---|---|---|
| `README.md` | this file | — | live |
| `docs/requirements-and-bootstrap-plan.md` | founding doc (A1–A8, R-\*, M0–M8) | — | draft v0.1 |
| `docs/decisions/` | decision records `DR-NNNN-*.md` | — | empty |
| `spec/SPEC.md` | core language spec, ≤ 15k tokens | M0 | planned |
| `spec/grammar.ebnf` | machine-readable grammar for constrained decoding (R-SYN-1) | M0 | planned |
| `spec/format.md` | canonical formatting rules (R-SYN-2) | M0 | planned |
| `spec/schemas/` | diagnostics, patch, and trace JSON schemas | M0 | planned |
| `conformance/` | golden cases: parse / fmt / type / eval / diag | M0 | planned |
| `sc-rs/` | Rust reference implementation — cargo workspace: `sc-syntax`, `sc-ids`, `sc-types`, `sc-core`, `sc-eval`, `sc-trace`, `sc-test`, `sc-store`, `sc-serve` | M1–M7 | planned |
| `stdlib/` | S0 standard library, self-tested (R-TEST-1) | M3 | planned |
| `bench/` | SUTRA-Bench: agent tasks, harness, Python/TS baselines (R-META-1) | M5 | planned |
| `context-packs/` | token-budgeted digests for agent consumption (R-CTX-2) | M5 | planned |
| `compiler-su/` | self-hosted S1 compiler — the DUT against the `sc-rs` golden model | M8 | planned |
| `corpus/` | synthetic example/training corpus (mitigation for the prior gap) | post-M5 | planned |

## Dialects and named artifacts

| Name | Meaning |
|---|---|
| **S0** | bootstrap dialect: HM types, ADTs, exhaustive match, contracts, typed holes, capabilities; explicit dictionaries instead of traits; no concurrency |
| **S1** | self-hosting dialect: + traits, structured concurrency + channels, capability-gated FFI |
| **S2+** | research: staged hygienic macros, static contract verification — explicitly quarantined |
| **`sc`** | the toolchain: CLI veneer over a long-lived JSON-RPC/MCP service (R-TOOL-1/7) |
| **`sc-rs`** | Rust reference implementation; retained permanently as golden model after self-hosting |
| **SUTRA-Bench** | agent-executed benchmark; the cost model every design change is priced against (R-META-2) |

## Roadmap

Full deliverables and exit criteria: founding doc §4.3. Compact view:

| ID | Scope | Exit gate (abridged) | Status |
|---|---|---|---|
| M0 | spec, grammar, schemas, 200–300 seed goldens | grammar unambiguous; two independent model sessions produce byte-identical `fmt` on the corpus | not started |
| M1 | lexer, parser w/ decl-boundary recovery, stable IDs, formatter | 10⁷-case round-trip fuzz clean | not started |
| M2 | HM typechecker, typed holes, structured errors w/ ranked fixes | type + error-quality goldens | not started |
| M3 | interpreter, capabilities + hermetic fakes, contracts w/ blame, test runner + shrinking | stdlib v0 self-tested | not started |
| M4 | trace → SQLite, bit-exact replay, provenance / first-divergence / post-hoc watch | regression bisected to the divergent event | not started |
| M5 | `sc serve` (query / digest / patch / test / trace), SUTRA-Bench | **the milestone that matters**: an agent restricted to the API beats its own Python baseline on tokens-to-green | not started |
| M6 | content-addressed store, hash-pinned deps | bit-reproducible builds across clean rooms | not started |
| M7 | bytecode VM + cost counters, perf contracts | 10⁶-case interp-vs-VM differential fuzz clean | not started |
| M8 | self-hosted S1 compiler | stage2 ≡ stage3 fixpoint; conformance parity; bench within 2× of `sc-rs` | not started |

## Conventions (binding on all repo content)

- Normative language is RFC-2119 (SHALL / SHOULD / MAY). Empirical claims carry **FACT** / **EST** / **INFER** tags.
- IDs are stable and never reused: requirements `R-<GROUP>-<N>`, asymmetries `A1–A8`, milestones `M0–M8`, decisions `DR-NNNN`. Requirement changes go through a DR.
- Decision records (`docs/decisions/DR-NNNN-title.md`) carry: status, context, decision, alternatives considered, requirement deltas, bench impact — the last mandatory and numeric once M5 lands.
- From M1 onward, every `.su` file in the repo is canonically formatted; CI rejects anything `sc fmt` would change. Conformance goldens are append-mostly; modifying an existing golden requires a DR.
- Commit subjects reference the IDs they touch, e.g. `M1: decl-boundary recovery in parser (R-SYN-3)`.
- Spec and toolchain are versioned independently; pre-1.0 breakage is allowed and recorded in DRs.

## For agents (yes, you)

Most contributors to this repository are expected to be language models. Ground rules:

1. **Load order:** this README (EST ~1.6k tokens) → founding doc (EST ~7k) → the spec/schema files relevant to your task once they exist. Do not load implementations to learn interfaces; that is what digests are for (R-CTX-2).
2. **Goldens outrank prose.** A disagreement between `conformance/` and any document is a documentation bug; file a DR.
3. **Do not invent APIs.** Pre-M5: cite the founding-doc line you are discharging. Post-M5: `sc query` replaces recall (R-CTX-4).
4. **Every change is traceable.** Name the R-ID or A-ID it serves. A change serving none is scope creep — see founding doc §2.9.
5. **Post-M5, design changes require bench deltas** (R-META-2). "It feels cleaner" is not a delta.
6. **A failing golden beats a prose bug report.** Prefer contributing the minimal case.

## Kill criterion

Kept in the README so it cannot be quietly forgotten. The zero-corpus prior is the existential risk (founding doc §2.10): models code best in languages they have seen, and SUTRA has never been seen. EST prediction: S0 loses to Python on small single-file scripts and must win on multi-module maintenance and debugging tasks, measured as tokens-to-green on SUTRA-Bench at M5. **If it does not win there, the thesis is falsified and the project stops.**

## Why not just use…

**Rust?** Closest existing approximation (errors-as-values, no implicit conversions, hermetic-leaning builds) — which is exactly why it hosts the reference implementation — but it is still built for human ergonomics: no decl-ID patching, no replay-native runtime, no token-budgeted interface digests. **Unison / Hazel / rr-Pernosco?** Each contributes one pillar (content addressing; typed holes; omniscient debugging). SUTRA's bet is the *combination* under one deterministic core, priced by a measured agent benchmark. Credits in founding doc §5. **Is it for humans at all?** Humans review renderings and own the DRs; the surface stays readable (the no-false-friends rule, R-SYN-5), but the ergonomic target is the loop.

## License and provenance

License TBD before M0 exit; default candidate Apache-2.0. Substantial portions of this repository are, by design, model-generated; per-commit provenance is tracked from the first commit.

---

*sūtra* (सूत्र): "thread; aphoristic rule" — the most token-efficient specification format ever shipped, written for interpreters with small context windows. This repo intends to return the favor.
