GOAL: The student evaluates an integral of a constant times e^x up to infinity and says whether it converges.
DESCRIPTION: The student is asked to evaluate ∫ from L to ∞ of k·e^x dx, for example ∫_4^∞ (7/2)e^x dx, and is told that ∞ is entered as inf and −∞ as minf. There are two boxes: the value (algebraic), and a dropdown completing "Therefore, the integral is …" with Convergent, Divergent, or "Divergent and convergent".
STRUCTURE: Two boxes shown together, each with its own single-node tree (`prt1`, `prt2`). They are marked independently.
RANDOMIZATION: `const` is (3 to 12)/(1 to 5) and `lower_limit` is a whole number from 2 to 6. The menu order is shuffled. `power` is drawn but never used.
ANSWER TESTS: The value is the limit as t → ∞, which is `inf` for every draw, tested with AlgEquiv. The dropdown must be "Divergent".
FEEDBACK: 1 or 0 per box, with no messages. The worked solution replaces ∞ with t, integrates with the exponential rule, takes the limit and states the conclusion.
KEYWORDS: improper integrals over an infinite interval; antiderivative of e^x; limits at infinity; convergence and divergence, improper integral, infinite upper limit, exponential, convergence, divergence, inf

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
