GOAL: The student integrates a rational function whose denominator has three distinct linear factors, by splitting it into partial fractions first.
DESCRIPTION: The student sees one integrand, the factored sum zz1/x + zz2/(const_1*x+const_2) + zz3/(x+const_3), and types its indefinite integral, a sum of logarithms plus a constant, into one algebraic box `ans4`. There is one part.
STRUCTURE: One part, one input, marked by `prt2`.
RANDOMIZATION: The numerators `zz1`, `zz2`, `zz3` are nonzero integers from -7 to 7. `const_1` and `const_2` are drawn from 1 to 5, and `const_3` from 1 to 4 but never equal to `const_2`. `const_4` (1 to 8) is drawn but never used.
ANSWER TESTS: The answer is `ta`, the sum of the three logarithmic integrals plus `c`. Node 0 uses the Int test with respect to x, so any antiderivative that differs only by a constant counts, provided it has a constant of integration.
FEEDBACK: If the logarithms are right but the constant is missing, the student gets 0.5 and is told so. Typing the partial-fraction split itself, not its integral, gets 0 and a message. Two more nodes are meant to give 0.5 for correctly integrating wrong partial fractions from an earlier part, with or without the constant. The worked solution sets up A, B and C, finds them by substituting the roots, then integrates term by term.
KEYWORDS: partial fractions with distinct linear factors; finding coefficients by substituting roots; integrals giving logarithms; constant of integration, partial fractions, rational function, logarithm, indefinite integral, linear factors, decomposition

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
