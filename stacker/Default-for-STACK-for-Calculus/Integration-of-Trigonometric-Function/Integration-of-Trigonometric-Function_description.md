GOAL: The student gives the antiderivative of a basic sine or cosine function, possibly negated, in z.
DESCRIPTION: The student evaluates ∫ p dz where p is sin z, cos z, −sin z or −cos z, and types the antiderivative in one algebraic box.
STRUCTURE: One part, one box, marked by `prt1` with one node.
RANDOMIZATION: The integrand `p` is one of sin(z), cos(z), −sin(z), −cos(z). `rdm` (2 to 5) is drawn but used only in a test case.
ANSWER TESTS: The right answer is the antiderivative plus c, for example −cos(z) + c. The Int test in z accepts any antiderivative with a constant of integration. Fractions must be in lowest terms.
FEEDBACK: No mistakes are recognised: right gets 1, otherwise 0. The Int test isn't quiet, so a missing constant shows STACK's own message. The worked solution states the antiderivative.
KEYWORDS: antiderivatives of sine and cosine, constant of integration, indefinite integral, antiderivative, sine, cosine, trigonometric function, constant of integration

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
