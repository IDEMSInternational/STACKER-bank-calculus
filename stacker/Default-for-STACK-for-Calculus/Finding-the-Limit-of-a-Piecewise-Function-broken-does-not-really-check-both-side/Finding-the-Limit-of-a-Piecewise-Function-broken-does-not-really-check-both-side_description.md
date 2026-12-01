GOAL: The student finds the limit at a point of a piecewise function whose value at that point differs from its formula v + k elsewhere.
DESCRIPTION: The student is asked for the limit as v → p of g(v), where g(v) = v + k for v ≠ p and g(p) is a constant such as pi or e. They enter the limit in one algebraic box.
STRUCTURE: One part, one box, one tree (`prt1`) with one node.
RANDOMIZATION: The variable is drawn from x, z, w, r, a, b, c, d. `point` is an integer from 1 to 10, and `point2` an integer from 1 to 10 different from it. The value at the point is drawn from pi, e, gamma, sqrt(pi), sqrt(e), 2pi, 3e, log(pi).
ANSWER TESTS: The answer is p + k, accepted in any equivalent form.
FEEDBACK: The tree recognises no mistakes: 1 or 0. In particular, answering with the value g(p) gets no specific feedback. The worked solution says it considers both sides, then substitutes p into v + k.
KEYWORDS: limits; piecewise functions; limit versus function value; continuity, limit, piecewise function, removable discontinuity, function value, approaching a point

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
