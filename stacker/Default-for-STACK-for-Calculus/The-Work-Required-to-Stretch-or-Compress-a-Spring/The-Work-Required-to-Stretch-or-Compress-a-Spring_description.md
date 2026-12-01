GOAL: The student finds a spring's constant from the force needed to compress it a known distance, then integrates the linear force to find the work done stretching it.
DESCRIPTION: The student reads that a force of F N (in the negative direction) compresses a spring d m from equilibrium, and is asked how much work is done to stretch it s m from equilibrium. One algebraic box takes the work.
STRUCTURE: One part, one box, one tree (`prt1`).
RANDOMIZATION: `force` is a whole number from 10 to 29, `spring_compress` one of 0.1, 0.3, 0.5, 0.7, and `spring_stretch` one of 0.1 to 0.7 in steps of 0.1.
ANSWER TESTS: The answer `ta` is the exact work, k s^2/2 with k = `force`/`spring_compress`. The tree first accepts any algebraically equivalent exact value; failing that, it accepts a value written to exactly 2 decimal places that matches `ta` rounded (NumDecPlaces at 2).
FEEDBACK: The exact value gets 1; a correct 2-decimal value gets 1 and "Well done for giving your answer correct to 2 decimal places". Anything else gets 0 with no message. Penalty 0.1 per wrong try. The worked solution finds k from F = kx, writes F(x) = kx, integrates from 0 to s, and gives the exact and rounded work.
KEYWORDS: Hooke's law, spring constant, work as the integral of force, definite integrals of linear functions, work, spring, Hooke's law, spring constant, definite integral, applications of integration, physics

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
