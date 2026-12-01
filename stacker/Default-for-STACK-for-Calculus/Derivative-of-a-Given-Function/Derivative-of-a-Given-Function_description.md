GOAL: The student differentiates a polynomial of four power terms term by term.
DESCRIPTION: The student finds f'(x) for f(x) = x^p1 + c2 x^p2 + c3 x^p3 + c4 x^p4 and types it into one algebraic box.
STRUCTURE: A single part marked by `prt1`.
RANDOMIZATION: The powers are drawn from separate ranges, `p1` 11 to 13, `p2` 8 to 10, `p3` 5 to 7, `p4` 2 to 4, so they never collide; `c2`, `c3`, `c4` are nonzero integers of size 2 to 7 with random signs.
ANSWER TESTS: The right answer is p1 x^(p1-1) + c2 p2 x^(p2-1) + c3 p3 x^(p3-1) + c4 p4 x^(p4-1); any equivalent form counts (AlgEquiv); decimals are refused.
FEEDBACK: A wrong answer scores 0 and recalls that a x^n has derivative a n x^(n-1), working the second term as an example. No worked solution.
KEYWORDS: power rule; constant multiple and sum rules, power rule, polynomial derivative, differentiate, term by term, high powers

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
