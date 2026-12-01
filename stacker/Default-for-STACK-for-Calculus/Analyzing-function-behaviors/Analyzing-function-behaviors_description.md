GOAL: The student decides from the sign of the exponent whether an exponential function shows continuous growth, continuous decay, or neither.
DESCRIPTION: The student is given two functions g(t) = C·e^(kt): (a) has a negative k, for example 1.37e^(−4t), and (b) a non-negative decimal k, for example 2915.4e^(0.62t). For each, a radio button chooses among "continuous decay, growth rate < 0", "continuous growth, growth rate > 0" and "neither". The text says "Explain", but there is nowhere to explain.
STRUCTURE: Two radio boxes, each with its own single-node tree, marked independently.
RANDOMIZATION: `const1` is a decimal from 0.5 to 2.49 and `power1` a whole number from −10 to −1. `const2` is 0 to 3999 plus `const1`, and `power2` is 0.00 to 0.99. The option order is shuffled.
ANSWER TESTS: Part (a) must be decay and part (b) must be growth, in every variant.
FEEDBACK: 1 or 0 per part, with no messages. The worked solution explains that a negative exponent gives decay and a positive one gives growth.
KEYWORDS: exponential functions; exponential growth and decay; continuous growth rate, exponential growth, exponential decay, growth rate, e^(kt), classify functions

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
