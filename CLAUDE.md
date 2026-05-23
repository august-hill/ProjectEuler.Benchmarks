# CLAUDE.md — ProjectEuler.Benchmarks

## This repo is PUBLIC

This is the only public repo in the 10-language Project Euler suite. The other 10 language repos (`ProjectEuler.{C,CPlusPlus,CSharp,Go,Java,JavaScript,Python,Rust,Zig,ARM64}`) are intentionally private. This repo serves as the public-facing benchmark report — methodology, aggregate timings, and project narrative — without revealing how any problem >100 was solved.

## Sanitization rules (CRITICAL — public repo)

PE's publishing rule (projecteuler.net/about#publish) restricts public solution discussion to problems 1–100. Everything in this repo is constrained by that:

### Allowed in this repo
- **Problem numbers** (`p221`, `problem_435`, etc.) — bare references are fine
- **Timing data** (ns, ms, ratios) — pure numbers reveal no algorithm
- **Methodology** — benchmark harness, warmup strategy, three-metric schema
- **Aggregate analysis** — language-vs-language ratios, fastest-on-average, etc.
- **Project narrative** — JOURNEY.md, README.md, story content
- **Anything for problems ≤100** — PE permits public discussion; answers, techniques, and code are all fine for these

### NEVER allowed in this repo (for problems >100)
- **Answer values** — no `answer` field in `data/*.json`, no answers in MDs
- **Algorithm or technique names** — never pair a problem number above 100 with the method used to solve it ("<technique> for pNNN", "pNNN is really a <classical problem>", "pNNN needs <data structure>").
- **Solution code** — no `.cpp` / `.py` / `.go` source files
- **Hints that narrow approach** — anything about the answer's size, sign, form or precision, the integer or float width a solve needs, the shape of the search space, or why one attempt was slow and another fast. Naming the kind of bug a solve had (overflow, truncation, precision) is a hint too.

## Pre-commit checklist

Before committing changes to this repo, scan for:
- `grep -rE '"answer"' data/` — should return nothing for problems >100
- New MDs/scripts that pair a specific problem number >100 with technique vocabulary
- `data/*.json.bak` or similar backup files (these should be gitignored)


## Verification protocol (cross-cutting reminder)

This repo doesn't run verification itself, but the suite's policy is: **no submission to projecteuler.net**; verify by independent **Go and C++ implementations** agreeing (2026-05-22 change — Python's wall cost above level 4 displaced it as C++'s pair; see `data/tiers.json` for the tiered language model). The 10 language CLAUDE.md files contain the full PE Project Rules block — apply them when working on any sibling repo.
