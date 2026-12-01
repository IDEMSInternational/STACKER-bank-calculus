GOAL: The student finds the antiderivative of a constant times the reciprocal of a variable, which is a logarithm plus a constant.
DESCRIPTION: The student is asked for the antiderivatives of k/v, shown as k*v^(-1), for example 7/t. They enter one algebraic expression that includes a constant of integration.
STRUCTURE: One part, one box, one tree (`prt1`) with four nodes.
RANDOMIZATION: The variable is drawn from y, z, p, r, t. The coefficient `numerator` is an integer from 2 to 15.
ANSWER TESTS: The answer is k*log(v) + c. The Int test with respect to the variable accepts any antiderivative with an arbitrary constant, and appears to accept log of the absolute value as well.
FEEDBACK: A logarithm without the constant gets 0, with a note that the constant was left off. Nodes 2 and 3 compare the answer with `inf` and `infinity`, meant for the power rule applied to the exponent -1; both give 0 and a hint. The worked solution states the general rule for a/v and then applies it to the given function.
KEYWORDS: indefinite integrals; antiderivative of 1/x as natural logarithm; constant of integration, antiderivative, indefinite integral, reciprocal, natural logarithm, ln, constant of integration

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
