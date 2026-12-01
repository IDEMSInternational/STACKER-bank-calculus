GOAL: The student identifies the initial principal in a monthly compound-interest expression for an account's value.
DESCRIPTION: The student is shown P*(1 + r/12)^N, for example 45670*(1 + 0.06/12)^144, as the value of an account after some years. They are asked for the initial deposit in N$ and enter a number in one algebraic box.
STRUCTURE: One part, one box, one tree (`prt1`) with one node.
RANDOMIZATION: `P` is a multiple of 10 from 500 to 100490. The annual rate is 0.04 to 0.08. The number of years `t` is an integer from 10 to 19, and N = 12t.
ANSWER TESTS: The answer is P exactly; floats are forbidden.
FEEDBACK: The tree recognises no mistakes: 1 or 0. The worked solution simply states the initial deposit.
KEYWORDS: compound interest formula P(1+r/n)^(nt); meaning of its parameters, compound interest, principal, initial deposit, investment account, monthly compounding

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
