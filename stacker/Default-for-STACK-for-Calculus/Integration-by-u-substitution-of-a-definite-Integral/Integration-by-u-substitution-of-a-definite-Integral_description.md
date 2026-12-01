GOAL: The student evaluates a definite integral of (t + 1)^2 times a power of (t − k), using the suggested substitution and the fundamental theorem.
DESCRIPTION: The student evaluates ∫ from m−1 to m of (t + 1)^2 (t − k)^r dt, for example ∫_1^2 (t + 1)^2 (t − 3)^2 dt, given the hint u = t − k, and types the exact number in one algebraic box.
STRUCTURE: One part, one box, marked by `prt1` with two nodes.
RANDOMIZATION: The upper limit `rdm1` is an integer from 1 to 3, and the lower limit is one less. The shift `rdm3` is from 1 to 4, and the power `rdm4` is 2 or 3.
ANSWER TESTS: The right answer is the exact value of the integral, a rational number. AlgEquiv accepts any equivalent form. Fractions must be in lowest terms. The word int is forbidden.
FEEDBACK: An antiderivative instead of a number gets 0 with a message saying it hasn't been evaluated. A worked solution substitutes u = t − k, expands, integrates, substitutes back and evaluates F at the limits. The evaluation steps are printed twice.
KEYWORDS: substitution in integrals, polynomial antiderivatives, fundamental theorem of calculus, evaluating at limits, definite integral, u-substitution, change of variable, polynomial, antiderivative, limits of integration, fundamental theorem

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
