GOAL: Find the inverse of a linear fractional function R(x) = (ax+b)/(cx+d).
DESCRIPTION: The student is shown R(x) = (aa*x+bb)/(cc*x+dd) with integer coefficients, for example (3x-7)/(2x+5), and types R^(-1)(x) as an expression in x in one algebraic box.
STRUCTURE: One part, one box, marked by `prt1` with a single node.
RANDOMIZATION: `aa` and `cc` are integers 2 to 4; `bb` and `dd` are each 1 to 15 with a random sign (`pm1`, `pm2`). No condition keeps aa*dd different from bb*cc.
ANSWER TESTS: The right answer is (bb - dd*x)/(cc*x - aa); algebraic equivalence, so any equivalent form is accepted. Decimals are refused, and numeric fractions in the answer must be in lowest terms.
FEEDBACK: A wrong answer scores 0 and gets a worked rearrangement: write y = R(x), swap x and y, multiply out, collect the y terms and divide, ending with the inverse. No particular mistake is recognised and there is no general worked solution. Penalty 0.1 per wrong attempt.
KEYWORDS: inverse functions, rational functions, rearranging equations, inverse function, rational function, linear fractional, swap x and y, rearrange, Mobius

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
