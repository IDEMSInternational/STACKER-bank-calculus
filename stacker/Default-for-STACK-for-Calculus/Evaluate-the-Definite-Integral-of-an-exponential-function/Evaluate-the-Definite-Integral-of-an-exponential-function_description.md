GOAL: The student evaluates the definite integral of e^(ax+b) between two small integer limits.
DESCRIPTION: Find ∫ e^(ax+b) dx from `lower` to `higher`. There is one algebraic box, and the expected answer is (e^(a·higher+b) − e^(a·lower+b))/a in exact form.
STRUCTURE: One part.
RANDOMIZATION: `lower` is an integer from 0 to 3. `higher` is `lower` plus 2 to 6. `a` is an integer from −5 to 5 other than 0, and `b` is an integer from −5 to 5.
ANSWER TESTS: AlgEquiv against `ta_1`, so any equivalent exact form counts.
FEEDBACK: The tree has the same four mistake nodes as the eˣ question, each for 0 marks: raising the exponent and dividing, wrong order of subtraction, leaving out the lower limit, adding the end values. Their messages quote the eˣ formula. Penalty 0.1. The worked solution writes the antiderivative (1/a)·e^(ax+b) and evaluates it between the limits.
KEYWORDS: integrating exponentials of a linear expression; fundamental theorem of calculus; definite integrals, definite integral, exponential, e^(ax+b), linear exponent, antiderivative, limits of integration

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
