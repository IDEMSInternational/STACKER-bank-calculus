GOAL: The student finds the mass of a disk from a power-law radial density, by integrating 2πx·ρ(x) from 0 to the radius.
DESCRIPTION: The student is told ρ(x) = c·x^p is the radial density of a disk, for example (7/4)x^(3/2), and asked for the mass of a disk of radius R. There is one algebraic box, and floats are forbidden.
STRUCTURE: One part, one box, one single-node tree.
RANDOMIZATION: `x_power` is 1/2 to 7/2 in steps of 1/2, `aa` is 1/4 to 9 in steps of 1/4, and `radius` is a whole number from 1 to 9.
ANSWER TESTS: The exact value of ∫ from 0 to R of 2πx·ρ(x) dx, tested with AlgEquiv, so any equivalent exact form counts, surds included.
FEEDBACK: 1 or 0, with no messages. The worked solution states m = ∫ 2πxρ(x) dx and evaluates it.
KEYWORDS: definite integrals of powers; mass from radial density; integration over thin rings, mass, radial density, disk, rings, definite integral, 2 pi x

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
