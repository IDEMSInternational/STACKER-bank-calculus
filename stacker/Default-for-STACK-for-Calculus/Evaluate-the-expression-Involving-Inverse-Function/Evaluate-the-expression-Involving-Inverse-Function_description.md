GOAL: The student integrates sqrt(1 - k w^2) by the trigonometric substitution w = sin(theta)/sqrt(k), arriving at an inverse sine.
DESCRIPTION: The student is told to use a trigonometric substitution to evaluate the integral of sqrt(1 - k w^2) dw, in one algebraic box.
STRUCTURE: A single part, marked by `prt1`.
RANDOMIZATION: `coeff_w` (k) is one of 2, 3, 5, 6, 7, 8, 10, 11, 12, 13 and 14 (the non-squares).
ANSWER TESTS: The model answer `ta` is Maxima's antiderivative plus c, checked with the Int test in w, so any correct antiderivative with any constant is accepted.
FEEDBACK: The right antiderivative without a constant gets 0.5 marks and a reminder. The derivative of the integrand, given instead, gets 0 marks. The worked solution substitutes, uses the Pythagorean identity and the double-angle formula for cos^2, integrates, and substitutes back to (asin(sqrt(k) w) + sqrt(k) w sqrt(1 - k w^2))/(2 sqrt(k)) + c.
KEYWORDS: trigonometric substitution w = sin(theta)/sqrt(k); Pythagorean identity; double-angle formula for cos^2; inverse sine; back-substitution; constant of integration, trigonometric substitution, sine substitution, inverse sine, arcsin, square root, indefinite integral

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
