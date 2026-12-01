GOAL: The student evaluates a polynomial at both ends of an interval, uses the change of sign to conclude that an equation has a root there, and names the Intermediate Value Theorem.
DESCRIPTION: The equation is b·x⁵ − x³ = a. (a) Find the value of b·x⁵ − x³ at x = c. (b) Find its value at x = d. Both are algebraic boxes, floats forbidden. (c) A dropdown asks whether b·x⁵ − x³ − a = 0 has a root in (c, d): yes, no, or cannot be determined. (d) A dropdown asks for the theorem that justifies (c): the Intermediate Value Theorem, among three wrong names.
STRUCTURE: Four parts are shown together, each with its own tree. (c) and (d) use (a) and (b) in the reasoning, but every part is marked on its own.
RANDOMIZATION: `bb` is an integer from 2 to 6, `cc` is one of −2, −1, 0, and `dd` is one of 1, 2, 3. `aa` is an integer strictly between the two endpoint values (`rand_with_prohib(ta1+1, ta2-1, [])`), so there is always a change of sign. The three wrong theorems are drawn at random from a list of eight (Substitution Rule, Chain Rule and so on).
ANSWER TESTS: (a) AlgEquiv against `ta1` = f(c). (b) AlgEquiv against `ta2` = f(d). (c) String test against "Yes, there exists a root". (d) String test against "The Intermediate Value Theorem".
FEEDBACK: There are no mistake nodes: each part is simply right or wrong. Penalty 0.1. The worked solution evaluates f at both ends, gives the values of f − a there, points out continuity and the change of sign, and names the theorem.
KEYWORDS: evaluating polynomials; continuity; change of sign; intermediate value theorem, intermediate value theorem, IVT, root existence, sign change, continuity, polynomial, interval

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
