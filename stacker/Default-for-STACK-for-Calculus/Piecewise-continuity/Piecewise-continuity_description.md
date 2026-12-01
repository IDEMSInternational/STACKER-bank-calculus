GOAL: The student decides whether a two-piece linear function is continuous at a point inside one piece and at the breakpoint where the pieces join.
DESCRIPTION: The student is given f(x) = `aa`x for x <= 6 and `bb`x + `cc` for x > 6, and asked whether f is continuous at x = 4 and at x = 6. They type "yes" or "no" in each of two text boxes.
STRUCTURE: Two independent boxes shown together, `ans1` (x=4) marked by `prt1` and `ans2` (x=6) by `prt2`.
RANDOMIZATION: `aa` is 2 or 3, `bb` is the other of 2 and 3, and `cc` is one of -3, -2, -1, 1, 2, 3. Since 6`aa` and 6`bb` + `cc` always differ, the answers are the same in every variant: continuous at 4, not continuous at 6.
ANSWER TESTS: x=4: "yes". x=6: "no". Both use a loose string match that ignores case and spacing.
FEEDBACK: Each box scores 1 or 0, with no particular mistakes recognised. Penalty 0.1. The worked solution says the function is a polynomial near x=4, then works out the left limit 6`aa` and the right limit 6`bb`+`cc` at x=6 and concludes they differ.
KEYWORDS: continuity; one-sided limits; piecewise functions; continuity of polynomials, continuity, piecewise function, one-sided limits, jump discontinuity, breakpoint

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
