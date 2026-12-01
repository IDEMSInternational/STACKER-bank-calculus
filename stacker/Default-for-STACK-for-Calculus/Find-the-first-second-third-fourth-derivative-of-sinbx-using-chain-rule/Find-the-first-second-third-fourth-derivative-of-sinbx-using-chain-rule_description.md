GOAL: The student finds the first four derivatives of sin(ax) or cos(ax) by applying the chain rule again and again.
DESCRIPTION: The student sees f(x) = cos(ax) or sin(ax), with a a whole number or a fraction, and answers four parts: a. f'(x), b. f''(x), c. f'''(x), d. f''''(x). Each part has its own algebraic box.
STRUCTURE: Four parts shown together, each with its own tree (`prt1` to `prt4`). Each part is marked against its own fixed answer, not against the student's earlier answers, so an error in (a) carried consistently into (b) still scores 0 in (b).
RANDOMIZATION: `bb` is -1 or 1 and picks cos (when 1) or sin (when -1). The coefficient `aa` is either the fraction `cc` = nn/dd or a whole number from 1 to 8. `nn` and `dd` are each a step-2 value from rand_with_step(2,8,2), doubled, so the fraction is a ratio of two of these even numbers (it can come out as 1).
ANSWER TESTS: Each box is compared by algebraic equivalence with the exact derivative: `ta1` = diff(fx,x), then `ta2`, `ta3`, `ta4`, each the derivative of the one before. Any equivalent form is accepted, and decimals are refused.
FEEDBACK: In each part a wrong answer gets 0 and a message showing the right step: the chain rule gives f'. For the later parts the message shows the factor a times the previous derivative with its sign changed, for example f'' = a·a·(-f) for part b. Each wrong try costs a penalty of 0.1. The worked solution differentiates once per part with the chain rule.
KEYWORDS: derivatives of sine and cosine, chain rule, higher-order derivatives, higher derivatives, chain rule, sine, cosine, second derivative, third derivative, fourth derivative

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
