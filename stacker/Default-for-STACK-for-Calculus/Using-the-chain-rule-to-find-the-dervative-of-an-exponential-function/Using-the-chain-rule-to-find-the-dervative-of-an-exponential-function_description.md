GOAL: Differentiate a constant base raised to a power of x, combining the rule for a^u with the chain rule.
DESCRIPTION: f(x) = a^(x^p). The student types f'(x) in one algebraic box. The answer is ln(a) a^(x^p) p x^(p-1).
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: The base `coef` is 3 to 102. The exponent `power` is either a whole number from 2 to 31 or a fraction (1 to 30)/(2 to 51).
ANSWER TESTS: The Diff test on x against the key, so any equivalent form counts.
FEEDBACK: Right or wrong only. The worked solution sets u = x^p and v = a^u, finds both derivatives and multiplies them.
KEYWORDS: chain rule, derivative of a^u, power rule, natural logarithm, chain rule, exponential function, derivative, constant base, composite function, power of x in exponent

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
