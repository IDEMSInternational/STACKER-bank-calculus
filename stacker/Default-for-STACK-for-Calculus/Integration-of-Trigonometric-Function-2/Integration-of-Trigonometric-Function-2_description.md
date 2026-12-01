GOAL: The student integrates cos^3·sin^2 by rewriting one cos^2 with the Pythagorean identity and substituting u = sin.
DESCRIPTION: The student finds ∫ cos^3(t) sin^2(t) dt, in a randomly chosen variable, and types the antiderivative in one algebraic box.
STRUCTURE: One part, one box, marked by `prt1` with four nodes in a chain.
RANDOMIZATION: The variable `bb` is one of z, t, x, y. The integrand is otherwise fixed.
ANSWER TESTS: The right answer is sin^3/3 − sin^5/5 + c in the drawn variable. Node 0 uses the Int test in that variable, quiet, which accepts any antiderivative with a constant of integration.
FEEDBACK: Every route other than the right answer scores 0; the nodes only choose a message. A derivative gets one message, the right answer left in u (checked by the Int test in u) another, and a missing constant a third. A worked solution rewrites, substitutes u = sin, integrates and substitutes back.
KEYWORDS: Pythagorean identity, substitution in integrals, power rule for integration, constant of integration, trigonometric integral, odd power of cosine, sine substitution, Pythagorean identity, antiderivative, u-substitution

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
