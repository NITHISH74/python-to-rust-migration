File: SKILL.md

---
name: "python-to-rust-migration"
description: "Convert a Python app to Rust with identical behaviour. Use whenever asked to port, rewrite or migrate Python files or projects to Rust, or to speed up a Python app using Rust."
---

# Python to Rust migration

Goal: a faster app that behaves exactly like the Python one. The running Python code is the specification. Compiling is not proof of correctness.

## Ground rules
- Same logic, same data handling, same prints, input prompts, log lines, errors, exit codes and output files.
- Do not fix bugs, refactor or add features while porting. Reproduce the behaviour and list suspected bugs for the user.
- Never edit or delete the Python files. Write Rust into a new `rust/` folder. Remove Python only after parity passes and the user approves.
- Port one module at a time. Do not start the next while the current one fails.
- Do not guess crate names, versions or APIs. Add dependencies with `cargo add` (latest stable) and check docs.rs.
- Before choosing a crate, check its last release and open issues. Tell the user if it looks unmaintained.
- Never report parity or a speed-up that you did not run and measure.

## Phase 1: Understand the whole application
1. List every `.py` file, config, model file, asset, environment variable and requirements file.
2. Check for Graphify: `graphify --version` or an existing `graphify-out/graph.json`.
   - Present: run `/graphify .` (or `graphify update .` if a graph exists). Read `graphify-out/GRAPH_REPORT.md`, then use `graphify query`, `graphify explain` and `graphify path` to trace flows.
   - Absent: go straight to step 3. Do not install it or ask the user to. No vector database is needed.
   - Graphify is optional. Use only the free local tool, never the hosted or paid service.
3. With or without the graph, read every Python file in full before porting it. The graph shows structure, not exact behaviour.
4. Write `MIGRATION.md` containing:
   - entry points and the end-to-end data flow
   - per file: purpose, functions, inputs, outputs, side effects
   - every print, input, log, exception message and exit path
   - every third-party library and the calls used
   - sources of randomness, time, network and model calls

## Phase 2: Record the Python behaviour
1. Run the existing tests. Note failures.
2. Collect sample inputs, including empty, broken, very large, non-English and Unicode cases.
3. For each sample save stdout, stderr, exit code, logs and output files under `golden/`.
4. Save intermediate values too (OCR boxes, text, scores, image arrays) so a mismatch can be traced to one step.
5. Record model and API responses and replay them in tests, because live calls vary between runs (for HTTP: vcrpy in Python, wiremock in Rust).
6. Time each stage (`cProfile` or `py-spy`) and record total time and peak memory.

## Phase 3: Decide what moves to Rust (needs user approval)
For each module choose one and give the reason:
- **Port**: CPU-bound Python (loops, pixel work, parsing, text processing, orchestration).
- **Call the same native engine from Rust**: OCR, ONNX, OpenCV. Speed of the engine itself will barely change.
- **Keep in Python**: diffusion, VLM or training code with no faithful Rust equivalent. Connect it with PyO3 or a separate process.

Say plainly if profiling shows most time is inside model inference or remote APIs: a rewrite will then give little speed-up.

Also choose the shape: a Rust extension called by Python (PyO3 + maturin, smallest risk) or a standalone Rust binary. Default to moving step by step with PyO3 and switching to a binary once all modules pass. Show the plan and wait for approval.

## Library mapping (verify each before use)
| Python | Rust candidates |
|---|---|
| argparse, click | clap |
| logging | tracing or log, with a custom format |
| dataclasses, pydantic | structs with serde; validator |
| json, yaml | serde_json; a maintained YAML crate |
| requests, httpx | reqwest with tokio |
| Pillow | image, imageproc |
| cv2 | opencv |
| numpy | ndarray |
| pytesseract | tesseract crate, or run the same `tesseract` binary with the same arguments |
| PaddleOCR, RapidOCR | ort with the same ONNX models; oar-ocr, paddle-ocr-rs (match pre and post-processing) |
| openai SDK | async-openai or reqwest |
| torch, transformers, diffusers | keep in Python, or ort / candle if outputs match |
| multiprocessing, threads | rayon, tokio |
| asyncio | tokio |
| sqlite3, psycopg, SQLAlchemy | rusqlite, sqlx or tokio-postgres with the same SQL and transactions; keep complex ORM code in Python |

If no crate matches, tell the user. Do not substitute a different algorithm silently.

## Phase 4: Translate
Order: leaf modules first, entry point last. Put the source file name at the top of each Rust file.

Rust practice: model data with structs and enums; borrow instead of cloning; return `Result` with `thiserror` or `anyhow`; no `unwrap` on input or I/O; no `unsafe` without a stated reason.

### Behaviour traps to check in every file
| Python | What to do in Rust |
|---|---|
| `round(2.5)` is 2 | use `round_ties_even`; check the digits argument separately |
| `//` and `%` follow the divisor's sign | write floor helpers; `/`, `%` and `div_euclid` differ for some negatives |
| integers never overflow | checked arithmetic, i128 or num-bigint |
| `5 / 2` is `2.5` | convert to f64 first; integer `/` gives 2 |
| `split()` with no argument trims and merges whitespace | use `split_whitespace`, never `split(' ')`; test unusual whitespace |
| `sorted()` and `sort()` are stable | use `sort_by` / `sort_by_key`, not `sort_unstable` |
| asyncio ordering, timeouts and cancellation | tokio behaves differently; test each path |
| `len(s)` and slicing count characters | use `chars()`, never byte indexes |
| negative and out-of-range slices are allowed | write a clamping helper |
| dict keeps insertion order | use IndexMap |
| `print(1.0)` shows `1.0`; `True`, `None`, lists have their own forms | write formatters; `{}` does not match |
| `input()` shows a prompt and strips the newline | flush stdout, trim only the line ending, handle EOF |
| logging goes to stderr with a set format | copy level names, format, timestamps, destination |
| `re` supports lookaround and backreferences; `split` keeps captured groups | regex crate does not; use fancy-regex or custom code |
| `json.dumps` adds spaces and escapes non-ASCII | custom serde_json formatter |
| empty string, list, 0 and None are false | write each condition explicitly |
| mutable default arguments and shared references | reproduce the shared state |
| try/except/finally, broad except | map every path, including partial writes |
| Rust image crates differ from Pillow and cv2 in resize, colour order, fonts, JPEG/PNG encoding | compare pixels; call OpenCV for cv2 code; if Pillow draws text and Rust cannot match, keep that step in Python |

## Phase 5: Prove equivalence
After each module:
1. `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test`.
2. Run Python and Rust on the same inputs and diff stdout, stderr, exit code, logs and files. Mask only timestamps and similar values, and list what was masked.
3. Text and integers must match exactly. For floats and image pixels, agree a tolerance with the user first.
4. Add generated or fuzzed inputs for parsing and text logic.
5. Never weaken a test or edit a golden file to make Rust pass.

If a difference cannot be removed, document it and ask the user. If they do not accept it, keep that module in Python, route calls back to it, and record the blocker in `MIGRATION.md`.

## Phase 6: Measure and hand over
- Benchmark a `--release` build against the Phase 2 numbers on the same inputs.
- Deliver: Rust project, `MIGRATION.md`, parity results, before and after timings, list of code left in Python, known differences, build and run commands.