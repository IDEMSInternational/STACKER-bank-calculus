GOAL: The student uses a secant substitution to evaluate a definite integral of a/(y⁴√(y² − b)) and gives it to four decimal places.
DESCRIPTION: Using a trig substitution, evaluate ∫ a/(y⁴·√(y² − b)) dy between two integer limits, rounded to 4 decimal places. There is one algebraic box.
STRUCTURE: One part.
RANDOMIZATION: `aa` is an integer from 1 to 5 and `bb` is 1 or 4. `lower_limit` is an integer from 2 to 11, and `upper_limit` is 1 to 10 above it.
ANSWER TESTS: AlgEquiv against `ta`, the value rounded to 4 decimals. In effect the student's decimal must equal it exactly.
FEEDBACK: No mistakes are recognised. Penalty 0.1. The worked solution substitutes y = √b·secθ, changes the limits to angles, reduces the integral to (a/b²)∫cos³θ dθ, uses u = sinθ and evaluates.
KEYWORDS: trigonometric substitution; secant substitution; integrating cos^3; definite integrals; rounding, trig substitution, secant substitution, definite integral, square root, y^2 minus a constant, decimal answer

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
