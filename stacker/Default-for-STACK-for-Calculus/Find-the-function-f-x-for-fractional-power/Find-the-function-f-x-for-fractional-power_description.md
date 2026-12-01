GOAL: The student recovers y = f(x) from dy/dx = x^(p/q), by the power rule for integrals.
DESCRIPTION: The student sees dy/dx = x^(p/q), for example x^(37/58), and types f(x) in one algebraic box. The expected answer is x^(p/q+1)/(p/q+1) + C.
STRUCTURE: One part, one box, one tree `prt1` with one node.
RANDOMIZATION: `power1` is a whole number from 4 to 103 and `power2` a whole number from 4 to 105, different from power1. The power is their ratio in lowest terms.
ANSWER TESTS: `ans1` is compared with `ta` = int(expr,x)+C by STACK's Int test with respect to x, which accepts any antiderivative up to an added constant. It appears to require a constant. Decimals are refused.
FEEDBACK: The question adds no mistakes of its own: a right answer gets 1 and anything else 0, plus whatever message the Int test gives. Each wrong try costs a penalty of 0.1. The worked solution says "integrate both sides" and states the result with C.
KEYWORDS: power rule for integration, fractional exponents, simple differential equations, constant of integration, differential equation, dy/dx, antiderivative, integral, fractional power, power rule

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
