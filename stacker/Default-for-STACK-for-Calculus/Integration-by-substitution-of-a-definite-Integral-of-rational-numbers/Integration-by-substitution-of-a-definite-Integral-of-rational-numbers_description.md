GOAL: The student evaluates exactly the integral of t·sqrt(t + k) over a unit interval, using the substitution u = sqrt(t + k).
DESCRIPTION: The student evaluates ∫ from m−1 to m of t·sqrt(t + k) dt, for example ∫_0^1 t·sqrt(t + 3) dt, given the hint u = sqrt(t + k), and types the exact value in one algebraic box.
STRUCTURE: One part, one box, marked by the tree `Result` with two nodes.
RANDOMIZATION: The upper limit `rdm1` is 1 or 2, and the lower limit is one less. The shift `rdm3` is an integer from 2 to 5.
ANSWER TESTS: The right answer is the exact value of the definite integral, a combination of surds. AlgEquiv accepts any equivalent form. Fractions must be in lowest terms. The word int is forbidden, so the student can't let STACK integrate.
FEEDBACK: An antiderivative instead of a number (its derivative equals the integrand) gets 0 with a message saying it hasn't been evaluated. A worked solution substitutes u = sqrt(t + k), integrates, and evaluates F(b) − F(a).
KEYWORDS: substitution in integrals; fractional powers; evaluating F(b) - F(a), definite integral, substitution, square root, exact value, fundamental theorem

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
