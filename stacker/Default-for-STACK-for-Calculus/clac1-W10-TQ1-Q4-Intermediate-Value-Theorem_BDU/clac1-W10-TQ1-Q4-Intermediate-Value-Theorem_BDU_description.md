GOAL: Evaluate a quintic at the two ends of an interval and use the intermediate value theorem to decide that it takes a given value in between.
DESCRIPTION: The student sees the equation `bb`x^5 - x^3 = `aa`. (i) Find the value of the polynomial at x = `cc`; (ii) at x = `dd` (algebraic boxes, numbers). (iii) Answer "yes" or "no": is there a root of `fx2` = `aa` in (`cc`, `dd`)? (iv) Type the name of the theorem that justifies it. Parts (iii) and (iv) take text.
STRUCTURE: Four parts shown together, each with its own tree; none is marked from another.
RANDOMIZATION: `aa` is one of 1, 2, 3; `bb` an integer from 2 to 6; `cc` one of -2, -1, 0; `dd` one of 1, 2, 3. There is no condition tying them, so the polynomial's value at `dd` is not always above `aa`.
ANSWER TESTS: (i) `ta1` = f(`cc`), (ii) `ta2` = f(`dd`), each any algebraically equal form. (iii) "yes" and (iv) "Intermediate Value Theorem", each with StringSloppy (case and spaces ignored, otherwise the same text).
FEEDBACK: No messages: each part scores 1 or 0. The worked solution states the two values, says the first is below `aa` and the second above, and concludes by the intermediate value theorem that there is a root. Penalty 0.1 per try.
KEYWORDS: evaluating polynomials, continuity of polynomials, intermediate value theorem, roots of equations, intermediate value theorem, IVT, existence of a root, continuity, polynomial, sign change, interval

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
