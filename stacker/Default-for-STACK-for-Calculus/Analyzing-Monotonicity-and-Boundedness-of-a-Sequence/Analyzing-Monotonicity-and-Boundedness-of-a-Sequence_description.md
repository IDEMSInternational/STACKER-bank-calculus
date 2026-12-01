GOAL: The student classifies a given sequence as increasing, decreasing or not monotonic, and says which bounds it has.
DESCRIPTION: The student is shown a sequence {a_n} for n = 1 to ∞, for example {1/(n^2+1)}. There are two dropdowns:
- Monotonicity: not monotonic, monotonic increasing, or monotonic decreasing.
- Boundedness: unbounded, bounded below, bounded above, or bounded above and below.
STRUCTURE: Two dropdowns shown together, each with its own single-node tree, marked independently.
RANDOMIZATION: `quest_info` is one of 7 preset sequences, each with its keyed answers: n(−1)^(n+2), log(n/2), 1/(n+1), 2^(−n+2), 1/(n^2+1), (−1)^n and (−1)^n + n.
ANSWER TESTS: Each dropdown must match the keyed string.
FEEDBACK:
- Monotonicity wrong: a reminder of the definitions of increasing, decreasing and monotonic.
- Boundedness wrong: a definition of bounded below/above that has the inequalities the wrong way round, followed by "Therefore this sequence is …", which states the answer.
The worked solution lists the first four terms and states both properties.
KEYWORDS: sequences; monotonic sequences; bounded sequences; upper and lower bounds, sequence, monotonic, increasing, decreasing, bounded, upper bound, lower bound

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
