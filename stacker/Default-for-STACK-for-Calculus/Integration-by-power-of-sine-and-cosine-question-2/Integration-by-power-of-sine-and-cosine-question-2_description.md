GOAL: The student integrates sin^2·cos^2 of one variable by reducing the powers with double-angle identities.
DESCRIPTION: The student finds ∫ sin(x)^2 cos(x)^2 dx, in a randomly chosen variable, and types the antiderivative in one algebraic box.
STRUCTURE: One part, one box, marked by `prt1` with three nodes in a chain.
RANDOMIZATION: The variable of integration `xx` is one of x, y, z, t. The integrand is otherwise fixed.
ANSWER TESTS: The right answer is Maxima's antiderivative plus c, equivalent to x/8 − sin(4x)/32 + c. Node 0 uses AlgEquiv against that expression including the letter c, so only that antiderivative with exactly the constant c is accepted.
FEEDBACK: Leaving out the constant (`mistake_2`) gets 0.5 with a message. Giving the derivative (`mistake_3`) gets 0 with a message. A worked solution writes the integrand as (½ sin 2x)^2, uses sin^2θ = ½(1 − cos 2θ), and integrates.
KEYWORDS: double-angle identities; power reduction of sine squared; integral of cosine of a multiple angle; constant of integration, trigonometric integral, sine squared, cosine squared, double angle, power reduction, antiderivative

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
