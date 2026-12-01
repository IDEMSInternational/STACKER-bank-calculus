GOAL: The student integrates sqrt(a^2*x^2+b^2)/x^4 using a tangent substitution.
DESCRIPTION: The student is asked to evaluate the integral of sqrt(var_num1^2*x^2+var_num2^2)/x^4 by trig substitution, and types the antiderivative with its constant into one algebraic box.
STRUCTURE: One part, one input `ans1`, marked by `prt1`.
RANDOMIZATION: `var_num1` is drawn from 2 to 4 and `var_num2` from 5 to 7.
ANSWER TESTS: The answer is `ta`, Maxima's integral plus `c`. Node 0 uses the Int test with respect to x (quiet), so any antiderivative with a constant counts.
FEEDBACK: Three mistakes are meant to be recognised: no constant (0.5), the constant subtracted (0.5), and the integrand differentiated instead (0). The worked solution gives a table of the three trig substitutions, substitutes x = (var_num2/var_num1)*tan(theta), rewrites in sine and cosine, sets u = sin(theta), and substitutes back.
KEYWORDS: trigonometric substitution x = (b/a) tan(theta); identity 1 + tan^2 = sec^2; rewriting in sine and cosine; substitution u = sin(theta); back-substitution to x, trigonometric substitution, tangent substitution, secant, square root, x^4, indefinite integral

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
