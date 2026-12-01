GOAL: Estimate the limit of (cos x - 1)/x as x tends to 0 from a table of values, after seeing that the function is undefined at 0.
DESCRIPTION: For f(x) = (cos x - 1)/x, in radians: (1) give f(0), answering NO if it has no value (text box); (2) fill a table with f at x = -0.5, 0.5, -0.25, 0.25, -0.1, 0.1, to 3 significant figures (six numerical boxes); (3) give the limit as x tends to 0 (algebraic box).
STRUCTURE: Three parts shown together, eight boxes, each with its own tree; part 3 draws on the pattern of the table but is not marked from it.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: (1) the text "NO", exact and case-sensitive (String). (2) The six values 0.245, -0.245, 0.124, -0.124, 0.0500, -0.0500, each checked with NumSigFigs to 3 significant figures, which also requires exactly 3 significant figures written (0.05 for 0.0500 fails). (3) 0, any equal form (AlgEquiv); answering NO is caught first.
FEEDBACK: A wrong f(0) is told that 0 makes the denominator zero, so f(0) is undefined. Each wrong table entry shows the substitution and the correct value. Answering NO in part 3 scores 0 with "There is a limit in this case"; any other wrong limit is told that the table gives 0. There is no worked solution. Penalty 0.1 per try.
KEYWORDS: limits, estimating a limit numerically from a table, radians, significant figures, division by zero, limit by table, numerical limit, cosine, undefined at zero, significant figures, radians, table of values

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
