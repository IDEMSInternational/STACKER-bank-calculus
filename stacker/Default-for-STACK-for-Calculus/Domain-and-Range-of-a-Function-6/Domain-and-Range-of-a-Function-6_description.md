GOAL: The student gives, as intervals, the domain and range of a function built from the absolute value of a quadratic.
DESCRIPTION: The student is given f(x) = a + c*|x^2 - k| and asked for (a) the domain and (b) the range, each in one algebraic box in STACK's interval syntax, with a table showing how to type each kind of interval (cc, oo, co, oc, with inf).
STRUCTURE: Two parts shown together, each with its own tree (`prt1` domain, `prt2` range), one mark each, independent.
RANDOMIZATION: `aa` (a) is a nonzero integer from -9 to 9 (size 1 to 9 with a random sign `pm1`); `bb` (k) is one of the perfect squares 1, 4, 9, 16, 25; `cc` (c) is from 1 to 10 and not equal to `aa`, a condition whose purpose is not clear.
ANSWER TESTS: (a) oo(-inf,inf). (b) co(a,inf), closed at a. Both by algebraic equivalence on intervals.
FEEDBACK: Each tree gives 1 or 0 with no mistake checks. A wrong domain is told absolute values can always be computed, so the domain is all reals; a wrong range is told c*|x^2 - k| >= 0, so f(x) >= a. Penalty 0.1 per wrong try. The worked solution argues the domain from polynomials and absolute value, then the range from the chain of inequalities. One question test checks that the model answers get full marks.
KEYWORDS: absolute value; domain; range; minimum of a function; interval notation, domain, range, absolute value, quadratic, minimum, interval notation, half-line

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
