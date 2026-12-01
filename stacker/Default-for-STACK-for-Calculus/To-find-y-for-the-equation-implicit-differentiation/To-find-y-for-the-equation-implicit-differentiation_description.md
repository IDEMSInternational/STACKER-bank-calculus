GOAL: The student differentiates implicitly an equation where a power of x plus a power of y equals a constant, and solves for y'.
DESCRIPTION: The student sees an equation such as 3x^4 + 5y^8 = 47 and types y' in terms of x and y into one algebraic box (decimals not accepted).
STRUCTURE: One part, one box, one tree (`prt1`) with a single node.
RANDOMIZATION: `power1` is either an even whole number from 2 to 8 or a fraction (1 to 10)/(2 to 11); the power of y, `power2`, is twice `power1`. The coefficients `c1` and `c2` are 1 to 10 and `const` 10 to 109.
ANSWER TESTS: The answer `ta` is -(`c1` p x^(p-1))/(`c2` 2p y^(2p-1)), obtained by solving for the placeholder `dz`; any algebraically equivalent form is accepted.
FEEDBACK: Right gets 1, anything else 0 with no message; penalty 0.1 per wrong try. The worked solution differentiates each term with respect to x, applies the chain rule to the y term, and solves for dy/dx.
KEYWORDS: implicit differentiation, power rule, chain rule for a function of y, solving a linear equation for dy/dx, implicit differentiation, dy/dx, derivative of y, chain rule, power rule, implicit curve

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
