GOAL: The student explores f(x) = (cos x - 1)/x near 0: sees that f(0) is undefined, tabulates values close to 0 and states the limit.
DESCRIPTION: The student is given f(x) = (cos(x) - 1)/x and told to answer NO for any part with no solution, otherwise to give 3 significant figures, in radians. Part 1 asks for f(0) in a text box (the answer is NO). Part 2 is a table to fill with f(x) at x = -0.5, 0.5, -0.25, 0.25, -0.1, 0.1, six numerical boxes. Part 3 asks for the limit of f(x) as x tends to 0 in an algebraic box.
STRUCTURE: Three parts shown together, each marked on its own (eight trees, one per box); the table is meant to lead to the limit, but no part is marked from another.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: Part 1: the exact text "NO" (string test, `ta1`). Part 2: each value to exactly 3 significant figures (NumSigFigs, 3), e.g. f(-0.5) = 0.245, f(0.1) = -0.0500. Part 3: 0, any equivalent form.
FEEDBACK: A wrong part 1 is told that f(0) = (1 - 1)/0 is not defined. A wrong table cell is shown the value computed to 3 significant figures. In `prt8`, a right limit gets "There is a limit in this case"; otherwise the answer NO is tested next and scores full marks, and anything else is told the limit is 0 from the table. The worked solution explains the division by zero, shows the completed table and finds the limit 0 by L'Hôpital's rule.
KEYWORDS: limits; estimating limits from a table; division by zero; significant figures; radians, limit, table of values, undefined, cosine, numerical estimate, x tends to 0

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
