# Metadata — top/Default-for-STACK-for-Calculus/Domain-and-Range-of-a-Function-7.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "STACK for Calculus", a Moodle XML export of 2026-11-27.
- **Title:** Domain and Range of a Function
- **Licence:** not stated.
- **Changed:** written out import-safe; plan written by code.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** the worked solution's `\(@aa@} - t}` written `\({@aa@} - t`, and `\(Dom(f) = \{ t \in mathbb{R} : \(0 \leq t \leq {@aa@} = ...` written `\(Dom(f) = \{ t \in \mathbb{R} : 0 \leq t \leq {@aa@} \} = ...`
- **Why:** a value printed as @aa@, a delimiter opened twice and a set never closed
- **Checked:** STACKER's tools/check_open_bank.py before: fails STACK's checks; after: clean.

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 1 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
