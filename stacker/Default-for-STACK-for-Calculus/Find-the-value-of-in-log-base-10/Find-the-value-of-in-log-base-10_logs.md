# Metadata — top/Default-for-STACK-for-Calculus/Find-the-value-of-in-log-base-10.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "STACK for Calculus", a Moodle XML export of 2026-11-27.
- **Title:** Find the value of 𝑑𝑦𝑑𝑥 in log-base-10
- **Licence:** not stated.
- **Changed:** written out import-safe; plan written by code.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** `logbase(b,a)` written `lg(b,a)`, the same arguments in the same order
- **Why:** STACK no longer supports logbase (since 2019) and refuses to run the question's tests; lg is its replacement
- **Checked:** STACKER's tools/check_open_bank.py before: fails STACK's checks; after: clean.

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 4 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
