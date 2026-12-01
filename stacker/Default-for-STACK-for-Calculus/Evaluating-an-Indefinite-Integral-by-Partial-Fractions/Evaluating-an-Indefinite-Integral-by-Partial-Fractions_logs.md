# Metadata — top/Default-for-STACK-for-Calculus/Evaluating-an-Indefinite-Integral-by-Partial-Fractions.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "STACK for Calculus", a Moodle XML export of 2026-11-27.
- **Title:** Evaluating an Indefinite Integral by Partial Fractions
- **Licence:** not stated.
- **Changed:** written out import-safe; plan written by code.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** 1 of the 80 deployed variants removed (seeds 1424027135)
- **Why:** on those the question variables fail (Division by zero), so a student given one gets a broken question; the other 79 run
- **Checked:** STACKER's tools/check_open_bank.py before: grading problems; after: passes, with warnings.

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 3 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
