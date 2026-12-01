GOAL: The student integrates sqrt(a^2*x^2-b^2)/(c*x) using a secant substitution, giving an answer that involves atan.
DESCRIPTION: The student is asked to evaluate the integral of sqrt(coef1^2*x^2-coef2^2)/(coef3*x) by trig substitution, and types the antiderivative into one algebraic box. A note shows how to type atan and sqrt.
STRUCTURE: One part, one input `ans1`, marked by `prt1`.
RANDOMIZATION: `coef1` is drawn from 2 to 6. `coef2` is drawn from 1 to 5, not equal to `coef1`. `coef3` is drawn from 1 to 5, not equal to `coef1`, with an undefined `coef` also in its exclusion list.
ANSWER TESTS: The answer is `ta`, built step by step from the substitution: (1/coef3)*(sqrt(coef1^2*x^2-coef2^2) - coef2*atan(...)) + c. Node 0 uses the Int test with respect to x (quiet), so any antiderivative with a constant counts.
FEEDBACK: A correct antiderivative with no constant gets 0.5 and a reminder. A differentiated integrand is meant to get 0 and a message. The worked solution gives a table of substitutions, substitutes x = (coef2/coef1)*sec(theta), assumes tan(theta) > 0, integrates, and substitutes back via tan(theta) and atan.
KEYWORDS: trigonometric substitution x = (b/a) sec(theta); identity sec^2 - 1 = tan^2; integrating tan^2; inverse tangent; back-substitution to x, trigonometric substitution, secant substitution, atan, arctan, square root, indefinite integral

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
