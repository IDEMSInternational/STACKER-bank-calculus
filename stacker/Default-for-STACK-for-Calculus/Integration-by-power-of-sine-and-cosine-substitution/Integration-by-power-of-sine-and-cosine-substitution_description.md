GOAL: The student integrates a multiple of sin^3(bx) by writing sin^2 as 1 − cos^2 and substituting u = cos(bx).
DESCRIPTION: The student finds ∫ a·sin^3(b·y) dy by substitution, for example ∫ 7 sin^3(3w) dw, and types the antiderivative in one algebraic box.
STRUCTURE: One part, one box, marked by `prt1` with four nodes in a chain.
RANDOMIZATION: The coefficient `aa` is an integer from 1 to 20, the inner coefficient `bb` from 1 to 6, and the variable `xx` one of y, z, p, w, q.
ANSWER TESTS: The right answer is Maxima's antiderivative plus c, equivalent to (a/b)(cos^3(bx)/3 − cos(bx)) + c. Node 0 uses AlgEquiv against that expression including c, so only that antiderivative with exactly the constant c is accepted.
FEEDBACK: Leaving out the constant gets 0.5. A derivative is meant to get 0 with a message. An answer left in u (`mistake_3`) gets 0.5. A worked solution rewrites the integrand, substitutes u = cos(bx), integrates in u and substitutes back.
KEYWORDS: Pythagorean identity; integration by substitution; odd powers of sine; constant of integration, sine cubed, trigonometric integral, substitution, odd power, cosine, antiderivative

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
