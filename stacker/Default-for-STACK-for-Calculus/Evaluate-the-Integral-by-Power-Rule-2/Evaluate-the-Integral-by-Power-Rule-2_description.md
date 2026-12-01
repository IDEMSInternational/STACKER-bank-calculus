GOAL: The student finds the antiderivative of e^(kx) for a negative integer k.
DESCRIPTION: Evaluate ∫ e^(kx) dx. There is one algebraic box, and the expected answer is (1/k)·e^(kx) + c.
STRUCTURE: One part.
RANDOMIZATION: `rdm` is an integer from −6 to −3.
ANSWER TESTS: Int test against `ta1` with respect to x. Any antiderivative with a constant counts.
FEEDBACK: If the answer differentiates to k·e^(kx) (the 1/k factor left out), the student gets 0 and a message about the missing factor. If it differentiates to eˣ, the student gets 0 and a message that the factor k was lost. Penalty 0.1. The worked solution reasons by inspection from the derivative of e^(kx).
KEYWORDS: integrals of exponential functions; reversing the chain rule; constant of integration, indefinite integral, exponential, e^(kx), antiderivative, negative coefficient

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
