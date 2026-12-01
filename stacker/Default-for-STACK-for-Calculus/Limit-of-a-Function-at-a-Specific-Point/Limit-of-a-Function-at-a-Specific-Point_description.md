GOAL: Use the squeeze theorem with two linear bounds that meet at x = c to find the limit of the function between them.
DESCRIPTION: The student is told that aa*x + bb <= f(x) <= x + (aa*cc + bb - cc) for x <= cc, for example 3x+2 <= f(x) <= x+6 for x <= 2, and types the limit of f(x) as x tends to cc in one algebraic box.
STRUCTURE: One part, one box, marked by `prt1` with a single node.
RANDOMIZATION: `aa` is an integer 2 to 6; `bb` is a nonzero integer -5 to 5; `cc` is 1 to 3.
ANSWER TESTS: The right answer is aa*cc + bb, the common value of the two bounds at cc; algebraic equivalence, decimals refused.
FEEDBACK: No message for a wrong answer. The general feedback is a worked solution with the squeeze theorem: both bounding limits equal aa*cc + bb, so the limit of f is that value. Penalty 0.1.
KEYWORDS: limits; squeeze theorem; limits of linear functions, squeeze theorem, sandwich theorem, bounding functions, inequality, limit, linear bounds

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
