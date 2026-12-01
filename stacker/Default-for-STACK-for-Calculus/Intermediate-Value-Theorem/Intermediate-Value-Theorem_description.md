GOAL: The student evaluates a decreasing cubic at the ends of an interval and uses the sign change to conclude, by the intermediate value theorem, that a root lies between them.
DESCRIPTION: The student is given f(x) = a − b·x − x^3 on [c, d], for example f(x) = 25 − 8x − x^3 on [−1, 3]. There are four parts: (i) f(c) and (ii) f(d), each a number in an algebraic box; (iii) whether f(x) = 0 has a root in the interval, typed "yes" or "no"; (iv) the name of the theorem that justifies it, typed as text.
STRUCTURE: Four parts shown together, each with its own tree (`prt1` to `prt4`), marked independently. Parts iii and iv are meant to follow from i and ii, but nothing links their marking.
RANDOMIZATION: `aa` is an integer from 20 to 29, `bb` from 7 to 9, `cc` one of −2, −1, 0, and `dd` one of 2, 3, 4.
ANSWER TESTS: Parts i and ii: the exact values of f(c) and f(d), any equivalent form (AlgEquiv). Part iii: "yes", compared with StringSloppy, which ignores case and spaces. Part iv: "Intermediate Value Theorem", compared with StringSloppy, so "intermediate value theorem" is accepted but "IVT" or "the intermediate value theorem" is not.
FEEDBACK: No mistakes are recognised; each part gets 1 or 0. A worked solution evaluates both values and invokes the theorem.
KEYWORDS: evaluating polynomials, continuity, intermediate value theorem, roots of equations, intermediate value theorem, IVT, root, cubic, sign change, continuity, interval

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
