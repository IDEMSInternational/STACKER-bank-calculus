GOAL: The student recovers y = f(x) from dy/dx = e^(kx), with k a fraction, by integrating.
DESCRIPTION: The student sees dy/dx = e^(kx), for example e^(5x/7), and types f(x) in one algebraic box. The expected answer is e^(kx)/k + C.
STRUCTURE: One part, one box, one tree `prt1` with one node.
RANDOMIZATION: `const` = (rand(10)+3)/(rand(10)+3), a ratio of two whole numbers from 3 to 12. It may reduce to a whole number, or to 1, which gives e^x.
ANSWER TESTS: `ans1` is compared with `ta` = int(expr,x)+C by STACK's Int test with respect to x, which accepts any antiderivative up to an added constant. It appears to require a constant of integration. Decimals are refused.
FEEDBACK: The question adds no mistakes of its own: a right answer gets 1 and anything else 0, plus whatever message the Int test gives. Each wrong try costs a penalty of 0.1. The worked solution says "integrate both sides" and states the result with C.
KEYWORDS: antiderivative of the exponential function, simple differential equations, constant of integration, differential equation, dy/dx, antiderivative, integral, exponential, e^(kx)

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
