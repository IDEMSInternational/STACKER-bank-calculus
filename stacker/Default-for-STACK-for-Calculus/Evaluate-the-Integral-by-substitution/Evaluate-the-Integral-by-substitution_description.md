GOAL: The student finds the antiderivative of a power of a linear expression, (a + b t)^n, by the linear substitution u = a + b t.
DESCRIPTION: The student is asked for the antiderivative of (a + b t)^n with respect to a variable that is t, x or z, for example the integral of (3 - 5x)^12 dx. There is one algebraic box.
STRUCTURE: A single part, marked by `prt1`.
RANDOMIZATION: `aa` is an integer from 1 to 5. `bb` is an integer from -8 to 8, not 0 or 1. `power` is an integer from 9 to 16. The variable `tt` is one of t, x and z.
ANSWER TESTS: The model answer `ta_1` is the antiderivative plus c, checked with the Int test in `tt`, so any correct antiderivative with any constant is accepted.
FEEDBACK: If the student differentiated instead of integrating, node 1 gives 0 marks and a reminder of the power rule; the LaTeX of that reminder is broken. Node 2 is meant to catch an answer left in u, also for 0 marks. Its hint is a fixed example with power 10 and 1 - t, which does not match the variant shown. The worked solution sets u = a + b t, gets dt = du/b, integrates in u and substitutes back.
KEYWORDS: u-substitution; power rule; reversing the chain rule; constant of integration, u-substitution, linear substitution, power of a linear expression, indefinite integral, antiderivative

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
