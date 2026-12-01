GOAL: The student evaluates the definite integral of sin(t) between two limits that are multiples of π/2.
DESCRIPTION: The student computes ∫ sin t dt from t1 to t2, for example from 3π/2 to 5π/2, and types the exact value in one algebraic box. The value is a whole number from -2 to 2.
STRUCTURE: One part, one box, one tree `prt1` with four nodes: a check of the right answer, then three mistake checks.
RANDOMIZATION: The lower limit `t_1` is one of 0, π/2, π, 3π/2, 2π, 5π/2, 3π, 7π/2. The upper limit `t_2` is t_1 plus one of π/2, π, 2π, 3π.
ANSWER TESTS: `ans1` is compared with `ta_1` = the exact integral by algebraic equivalence. Decimals are refused.
FEEDBACK: A right answer gets 1, quietly. The three mistake nodes all score 0, with messages for adding the two values instead of subtracting, leaving out the lower limit, and subtracting in the wrong order. But their values are fixed numbers worked out for the limits 0 and π only (0, 1 and -2), whatever limits were drawn. Each wrong try costs a penalty of 0.1. The worked solution writes [-cos t] between the limits and states the value.
KEYWORDS: definite integrals, antiderivative of sine, fundamental theorem of calculus, values of cosine at multiples of pi/2, definite integral, sine, cosine, limits of integration, fundamental theorem of calculus, pi

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
