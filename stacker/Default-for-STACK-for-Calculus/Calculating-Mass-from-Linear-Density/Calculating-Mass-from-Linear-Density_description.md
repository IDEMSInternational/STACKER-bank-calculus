GOAL: The student finds the mass of a thin rod by integrating its linear density sin x or cos x over an interval.
DESCRIPTION: A rod lies on the x-axis over [a, b], for example [3π/4, 3π/2], with density ρ(x) = sin x or cos x. The student gives the mass in one algebraic box. Floats are forbidden, so an exact value is expected.
STRUCTURE: One part, one box, one single-node tree.
RANDOMIZATION:
- ρ is sin or cos.
- a = π·den/num, with `num` even from 2 to 16 and `den` even from 2 to 32.
- b = a + one of π, π/2, 3π/2, π/4, 3π/4, 2π/3 or π/3.
ANSWER TESTS: The exact value of ∫ from a to b of ρ dx, tested with AlgEquiv, so any equivalent exact form counts.
FEEDBACK: 1 or 0, with no messages. The worked solution writes m = ∫ρ dx, the antiderivative and the value.
KEYWORDS: definite integrals; antiderivatives of sine and cosine; mass from linear density; exact trigonometric values, mass, linear density, thin rod, definite integral, sine, cosine

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
