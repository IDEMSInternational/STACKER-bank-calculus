GOAL: The student integrates a power of t times ln t by parts.
DESCRIPTION: The student evaluates the indefinite integral of t^n·log(t) with respect to t, for example ∫ t^3 log(t) dt, and types the antiderivative in one algebraic box.
STRUCTURE: One part, one box, marked by one tree (`prt1`).
RANDOMIZATION: The power n (`rdm`) is an integer from 2 to 6. The variable is always t.
ANSWER TESTS: The right answer is the antiderivative t^(n+1)·log(t)/(n+1) − t^(n+1)/(n+1)^2 + c. The Int test with respect to t accepts any antiderivative, any constant name, if a constant of integration is included. Fractions must be in lowest terms.
FEEDBACK: No mistakes are recognised: a right answer gets 1 and anything else 0. The Int test is not quiet, so a student who leaves out the constant sees STACK's own message about it, and still scores 0. A worked solution sets u = log t and dv = t^n dt and works through uv − ∫v du.
KEYWORDS: integration by parts; derivative of ln; power rule; constant of integration, integration by parts, natural logarithm, ln, power of t, antiderivative

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
