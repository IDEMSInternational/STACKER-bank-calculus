GOAL: The student reads a drug-concentration model C(t) = k a^t, says whether it shows exponential growth or decay, and gives the factor per minute.
DESCRIPTION: The student sees C(t) = k (a)^t for a medicine's concentration in mg/l, t minutes after it is taken, with a shown to 2 decimal places. They pick "Decay" or "Growth" from two radio buttons and type the factor in an algebraic box.
STRUCTURE: Two boxes, each with its own tree (`prt1` for the choice, `prt2` for the factor), shown together and independent.
RANDOMIZATION: `aa` is a whole number from 80 to 119 and `bb` a two-place decimal from 0.60 to 0.99; the order of the two options is shuffled.
ANSWER TESTS: `prt1` checks that the option chosen is the right one, "Decay" (`tac` = 1). `prt2` first checks the factor against `bb` with NumDecPlaces at 2 places; if that fails, it accepts any algebraically equivalent value of `bb` (for example 0.7 for 0.70, or 7/10). Both routes give 1.
FEEDBACK: Each box gets 1 or 0 with no messages (the factor tree is quiet). Penalty 0.1 per wrong try. The worked solution recalls that k a^x grows when a > 1 and decays when 0 < a < 1, and states that this model decays with factor `bb`.
KEYWORDS: exponential functions, base above or below 1, growth factor and decay factor, exponential decay, exponential growth, decay factor, growth factor, medicine concentration, exponential model

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
