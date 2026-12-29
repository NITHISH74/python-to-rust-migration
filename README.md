# python-to-rust-migration
Agent skill: convert a Python app to Rust with identical behaviour, verified by golden-file parity tests.

The running Python code is the specification: golden-file parity tests, not just compilation, decide whether the port is correct. The skill covers crate selection with maintenance checks, Python-to-Rust behaviour traps (integer division, float formatting, string indexing, dict order, regex features, image encoding), approval gates for the migration plan, and honest benchmarking.

## Install

```
npx skills add NITHISH74/python-to-rust-migration
```

Or browse it on skills.sh once the repository is public: https://skills.sh/NITHISH74/python-to-rust-migration

## Usage

Ask your agent to port, rewrite, migrate, or speed up a Python app using Rust. The skill activates automatically from its description.

## Files

- `SKILL.md` — the skill (name and description in YAML frontmatter, instructions in the body).