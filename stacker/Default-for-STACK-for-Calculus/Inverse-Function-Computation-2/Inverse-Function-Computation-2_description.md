GOAL: Find the inverse of a linear fractional function whose numerator and denominator have the same x coefficient.
DESCRIPTION: The student is shown R(x) = (aa*x+bb)/(aa*x-dd), for example (3x+4)/(3x-7), and types R^(-1)(x) in one algebraic box.
STRUCTURE: One part, one box, marked by `prt1` with a single node.
RANDOMIZATION: `aa` is an integer 2 to 4; `bb` and `dd` are each 1 to 15 with a random sign (`pm1`, `pm2`). No condition keeps bb different from -dd.
ANSWER TESTS: The right answer, `ta`, is found by Maxima solving x = R(y) for y; it equals (dd*x + bb)/(aa*(x-1)). Algebraic equivalence, any equivalent form; decimals refused; numeric fractions must be in lowest terms.
FEEDBACK: A wrong answer scores 0. Its feedback is copied from another question: it works with (aa*x+bb)/(cc*x+dd), a function with `cc` and +dd, and ends with the inverse (bb-dd*x)/(cc*x-aa), which is not the inverse of the function asked. The general feedback is a correct worked solution: replace R(x) by y, swap x and y, clear the denominator and solve, with a note that the function must be one-to-one for an inverse to exist. Penalty 0.1.
KEYWORDS: inverse functions, rational functions, rearranging equations, one-to-one functions, inverse function, rational function, linear fractional, swap x and y, solve for y, bijective

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
