GOAL: The student evaluates a definite integral of a linear polynomial times e^(kx) using integration by parts.
DESCRIPTION: Evaluate ∫ (u)·e^(a·x/b) dx from `lower_limit` to `upper_limit`, where u is a linear polynomial. There is one algebraic box and the answer is exact.
STRUCTURE: One part.
RANDOMIZATION: `aa` is an integer from 1 to 4 and `bb` = `aa` + 2. `cc` is an integer from 0 to 3. u is either bb·cc + aa·x or aa + bb·x. `lower_limit` is from 0 to 3 and `upper_limit` is 1 to 3 above it.
ANSWER TESTS: AlgEquiv against `ta`, the exact value of the integral, so any equivalent form counts.
FEEDBACK: Four mistake nodes each give 0.5: an antiderivative plus c (`sans_1`), swapped limits (`sans_2`), "an antiderivative without the constant" (`sans_3`), and the right value plus a constant (`sans_4`). Penalty 0.1. The worked solution picks u and dv, finds du and v, applies the parts formula with the limits, and ends with a general formula for ∫ eᵘ du.
KEYWORDS: integration by parts; integrals of exponentials; definite integrals; fundamental theorem of calculus, integration by parts, definite integral, exponential, linear times exponential, u dv

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
