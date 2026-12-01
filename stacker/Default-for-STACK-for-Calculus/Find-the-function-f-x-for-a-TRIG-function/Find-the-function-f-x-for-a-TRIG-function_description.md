GOAL: The student recovers y = f(x) from dy/dx equal to one trigonometric function of x, by integrating.
DESCRIPTION: The student sees dy/dx = sin(x) (or cos, tan, csc or cot of x) and types f(x) in one algebraic box. The expected answer includes a constant of integration.
STRUCTURE: One part, one box, one tree `prt1` with one node.
RANDOMIZATION: `trig` is chosen from sin, cos, tan, csc and cot. The derivative is that function of x, with no coefficient.
ANSWER TESTS: `ans1` is compared with `ta` = int(expr,x)+C by STACK's Int test with respect to x. That test accepts any antiderivative up to an added constant and appears to require the student to include a constant of integration. It appears also to accept the ln|...| forms against Maxima's own forms, such as log(sec(x)) for tan and -log(csc(x)+cot(x)) for csc. Decimals are refused.
FEEDBACK: The question adds no mistakes of its own: a right answer gets 1 and anything else 0, plus whatever message the Int test gives (for example a missing constant). Each wrong try costs a penalty of 0.1. The worked solution says "integrate both sides" and states the result with C. It does not show how each antiderivative is found.
KEYWORDS: antiderivatives of sin, cos, tan, csc and cot, simple differential equations, constant of integration, differential equation, dy/dx, antiderivative, integral, trigonometric, sin, cos, tan, csc, cot

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
