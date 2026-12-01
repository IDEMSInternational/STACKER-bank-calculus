GOAL: Integrate sqrt(1 - k w^2) with a sine substitution and give the answer back in terms of w.
DESCRIPTION: The student finds the indefinite integral of sqrt(1 - k*w^2) dw by trig substitution and types an antiderivative, with a constant, in one algebraic box.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: `coeff_w` is one of 2, 3, 5, 6, 7, 8, 10, 11, 12, 13, 14.
ANSWER TESTS: The answer `ta` is Maxima's antiderivative plus `c`, compared with AlgEquiv. So any equivalent form counts, but only with the constant named exactly `c`.
FEEDBACK: The right antiderivative without the constant gets 0.5, with a reminder to add the constant. Typing the derivative of the root instead gets 0, with a comment. The worked solution lists the three standard substitutions, sets w = sin(theta)/sqrt(k), uses cos^2 = (1 + cos 2theta)/2, and returns to w: (arcsin(sqrt(k) w) + sqrt(k) w sqrt(1 - k w^2))/(2 sqrt(k)) + c.
KEYWORDS: trigonometric substitution, integral of cos squared, double angle identities, inverse sine, constant of integration, trig substitution, sine substitution, square root integral, indefinite integral, inverse sine, antiderivative

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
