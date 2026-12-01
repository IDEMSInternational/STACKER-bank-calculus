# Metadata — top/Default-for-STACK-for-Calculus/Evaluating-a-Limit.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "STACK for Calculus", a Moodle XML export of 2026-11-27.
- **Title:** Evaluating a Limit
- **Licence:** not stated.
- **Changed:** written out import-safe; plan written by code.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** the tree's String test of the answer against `NO` is now AlgEquiv
- **Why:** the String test now needs strings on both sides ("The teacher's answer should be a string, but is not"), so the right answer NO scored 0 on every variant, in Moodle too
- **Checked:** STACKER's tools/check_open_bank.py before: grading problems; after: clean.

## Entry 3 — its copies removed (STACKER issue #74)

- **Changed:** nothing in this question. Its copies, the same text, variables and grading, were removed:
  - calculus: `Default-for-STACK-for-Calculus/Evaluating-a-Limit-2` (the same file)
- **Why:** one copy of each question in the banks STACKER reads (Michele, 2026-11-28). This one was kept: in the index, its check level, then its fixes, tests and variants (tools/community_duplicates.py).

## Entry 4 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 3 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
