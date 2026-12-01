GOAL: The student evaluates the definite integral of eˣ between two integer limits.
DESCRIPTION: Find ∫ eˣ dx from `lower` to `higher`. There is one algebraic box, and the expected answer is e^higher − e^lower in exact form.
STRUCTURE: One part.
RANDOMIZATION: `lower` is an integer from −10 to 10. `higher` is an integer from −3 to 10 other than `lower`, so the upper limit can be below the lower one.
ANSWER TESTS: AlgEquiv against `ta_1`, so any equivalent exact form counts. Floats are allowed but would not match the exact value.
FEEDBACK: Four mistakes are recognised, each for 0 marks with a reminder that ∫ eˣ dx from a to b = eᵇ − eᵃ: treating eˣ like a power (e^(x+1)/(x+1)); subtracting in the wrong order; leaving out the lower limit; adding the two end values. Penalty 0.1. The worked solution uses the fundamental theorem of calculus.
KEYWORDS: antiderivative of e^x; fundamental theorem of calculus; definite integrals, definite integral, exponential, e^x, fundamental theorem of calculus, antiderivative, limits of integration

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
