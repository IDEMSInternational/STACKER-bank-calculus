GOAL: The student recovers y = f(x) from dy/dx = 1/x^n for a small n, by integrating: a natural log when n = 1, the power rule otherwise.
DESCRIPTION: The student sees dy/dx = 1/x^n with n from 1 to 4 and types f(x) in one algebraic box. The expected answer is ln x + C when n = 1, or -1/((n-1)x^(n-1)) + C otherwise.
STRUCTURE: One part, one box, one tree `prt1` with one node.
RANDOMIZATION: `power2` is a whole number from 1 to 4 and sets the power n. `power1` is fixed at 1.
ANSWER TESTS: `ans1` is compared with `ta` = int(expr,x)+C by STACK's Int test with respect to x, which accepts any antiderivative up to an added constant. It appears to require a constant, and appears to accept ln|x| as well as Maxima's log(x). Decimals are refused.
FEEDBACK: The question adds no mistakes of its own: a right answer gets 1 and anything else 0, plus whatever message the Int test gives. Each wrong try costs a penalty of 0.1. The worked solution says "integrate both sides" and states the result with C.
KEYWORDS: antiderivative of 1/x (natural log), power rule with negative exponents, simple differential equations, constant of integration, differential equation, dy/dx, antiderivative, integral, rational function, 1/x^n, natural log

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
