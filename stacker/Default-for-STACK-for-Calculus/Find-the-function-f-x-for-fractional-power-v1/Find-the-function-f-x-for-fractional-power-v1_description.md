GOAL: The student recovers y = f(x) from dy/dx = x^(1/n), a root of x, by the power rule for integrals.
DESCRIPTION: The student sees dy/dx = x^(1/n) with n from 1 to 4, for example x^(1/3), and types f(x) in one algebraic box. The expected answer is x^(1/n+1)/(1/n+1) + C.
STRUCTURE: One part, one box, one tree `prt1` with one node.
RANDOMIZATION: `power2` is a whole number from 1 to 4. The power is 1/power2, so it is one of 1, 1/2, 1/3, 1/4.
ANSWER TESTS: `ans1` is compared with `ta` = int(expr,x)+C by STACK's Int test with respect to x, which accepts any antiderivative up to an added constant. It appears to require a constant. Decimals are refused.
FEEDBACK: The question adds no mistakes of its own: a right answer gets 1 and anything else 0, plus whatever message the Int test gives. Each wrong try costs a penalty of 0.1. The worked solution says "integrate both sides" and states the result with C.
KEYWORDS: power rule for integration, fractional exponents, roots, simple differential equations, constant of integration, differential equation, dy/dx, antiderivative, integral, root, fractional power, power rule

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
