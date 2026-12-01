GOAL: The student finds the domain and range of a sum of two square roots in t, as closed intervals.
DESCRIPTION: The student is given f(t) = sqrt(a - t) + sqrt(b*t) and asked for (a) the domain and (b) the range, each in one algebraic box in STACK's interval syntax, with a table of the syntax (cc, oo, co, oc, with inf).
STRUCTURE: Two parts shown together, each with its own tree (`prt1` domain, `prt2` range), one mark each, independent.
RANDOMIZATION: `aa` (a) is drawn from 7 to 16 and `bb` (b) from 2 to 6; the expression is kept unsimplified.
ANSWER TESTS: (a) cc(0,a), by algebraic equivalence. (b) the key is cc(sqrt(a), sqrt(a*b)), the values at the two ends of the domain, by algebraic equivalence; floats are forbidden.
FEEDBACK: Each tree gives 1 or 0 with no mistake checks. A wrong domain is shown both conditions and the interval [0, a], but told to enter it as t >= 0 and t <= a, not in the interval syntax asked for. A wrong range gets no feedback. Penalty 0.1 per wrong try. The worked solution finds the domain, then evaluates f at the two ends and claims the range runs between them.
KEYWORDS: domain of square root functions; linear inequalities; continuity; extreme values on a closed interval; interval notation, domain, range, square root, sum of roots, closed interval, interval notation, extreme values

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
