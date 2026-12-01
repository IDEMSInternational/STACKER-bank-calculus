GOAL: The student computes a limit at infinity of the form (1 + 1/(linear))^(linear), after cancelling a common factor, and gets a power of e.
DESCRIPTION: The question is in Italian. It asks for the limit as x tends to infinity of (1 + f(x)/g(x))^(h x + k), where g(x) = f(x)(p x + q), so the fraction reduces to 1/(p x + q). The answer is e^(h/p), in one algebraic box.
STRUCTURE: One part.
RANDOMIZATION: The draws are `ff1` from 2 to 6, `ff2` from 1 to 4, `gg1` from 3 to 5, `gg2` from 2 to 4, `hh1` from 2 to 7 and `hh2` from 1 to 3.
ANSWER TESTS: The key is `ta1`, written e^{hh1/gg1}, by algebraic equivalence. Decimals are refused.
FEEDBACK: There is no feedback beyond right or wrong. The worked solution, in Italian, simplifies the fraction, substitutes y = p x + q, uses (1 + 1/y)^y -> e, and finds the exponent's limit h/p. The penalty is 0.1 a try.
KEYWORDS: limits at infinity; e as the limit of (1+1/y)^y; simplifying rational expressions; exponent rules, limit at infinity, Euler number, e, 1 to the power infinity, indeterminate form, exponential limit, Napier

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
