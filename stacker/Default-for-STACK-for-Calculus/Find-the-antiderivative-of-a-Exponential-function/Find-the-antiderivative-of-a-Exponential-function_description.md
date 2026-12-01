GOAL: The student integrates e^(ax) for a unit fraction a, keeping the factor 1/a that undoes the chain rule.
DESCRIPTION: The student integrates e^(x/n) with respect to x, for n from 2 to 5, in one algebraic box.
STRUCTURE: One part, marked by `prt1`. A second tree, `Result`, repeats the same nodes.
RANDOMIZATION: `rdm` is 1/2, 1/3, 1/4 or 1/5.
ANSWER TESTS: The key is n·e^(x/n) + c, accepted up to an added constant (Int test). The answer must be in lowest terms.
FEEDBACK: An answer whose derivative is (1/n)e^(x/n), that is e^(x/n) without the factor, gets 0 and the reminder that ∫ e^(ax) dx = (1/a)e^(ax) + c. An answer whose derivative is e^x gets 0 and is told the factor in the exponent was lost. The worked solution shows the integral by inspection. The penalty is 0.1 per extra try.
KEYWORDS: antiderivatives; exponential function; reverse chain rule; constant of integration, antiderivative, indefinite integral, exponential, e^(ax), integration, chain rule

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
