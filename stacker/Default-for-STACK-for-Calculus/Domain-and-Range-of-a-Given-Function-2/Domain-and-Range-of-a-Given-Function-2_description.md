GOAL: The student writes the domain and range of a quadratic as intervals, using its completed-square form for the range.
DESCRIPTION: The student is given a monic quadratic f(x) = x^2 + p*x + q and asked for the domain and the range, each in one algebraic box in STACK's interval syntax, with a table of how to type each kind of interval (cc, oo, co, oc, with inf).
STRUCTURE: Two boxes shown together, each with its own tree (`prt1` domain, `prt2` range), one mark each, independent.
RANDOMIZATION: The quadratic is (x - r1)(x - r2) + c expanded, with r1 and r2 signed integers of size 1 to 8 (`aa`, `bb`, signs `pm1`, `pm2`) and `cc` from 1 to 8. The minimum `yv` can be a fraction.
ANSWER TESTS: Domain: oo(-inf,inf). Range: co(yv,inf), closed at the minimum. Both by algebraic equivalence on intervals.
FEEDBACK: Each tree gives 1 or 0 with no mistake checks. A wrong domain is told polynomials are defined on all reals; a wrong range gets no feedback. Penalty 0.1 per wrong try. The worked solution writes f in canonical form a(x + b/2a)^2 - (b/2a)^2 + c, simplifies it to (x + h)^2 + k, and reads off the range y >= k. One question test checks full marks for the model answers.
KEYWORDS: domain of a polynomial; range of a quadratic; canonical form; completing the square; interval notation, domain, range, quadratic, canonical form, completing the square, vertex, interval notation

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
