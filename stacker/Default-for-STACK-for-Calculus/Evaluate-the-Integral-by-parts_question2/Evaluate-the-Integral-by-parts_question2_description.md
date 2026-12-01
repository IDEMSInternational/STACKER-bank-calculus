GOAL: The student finds the antiderivative of e^(ax)·cos(cx) by integrating by parts twice and solving for the integral.
DESCRIPTION: Evaluate ∫ e^(a·x)·cos(a·x/b) dx. There is one algebraic box for the antiderivative.
STRUCTURE: One part.
RANDOMIZATION: `aa` is an integer from 3 to 6 and `bb` = `aa` + 2.
ANSWER TESTS: Int test against `ta` (Maxima's antiderivative plus c) with respect to x, its messages hidden. Any antiderivative with a constant counts.
FEEDBACK: The right antiderivative without a constant gets 0 marks and a reminder about the constant. A second node, meant for differentiating instead of integrating, repeats the missing-constant check and has no message. Penalty 0.1. The worked solution takes u = e^(ax) and dv = cos dx, applies parts twice, and rearranges to the answer.
KEYWORDS: integration by parts twice; cyclic integrals; integrals of exponentials and cosines, integration by parts, e^ax cos, cyclic integral, exponential times cosine, indefinite integral

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
