GOAL: Show how reflections in the axes and a downward shift change the graph and equation of f(x) = e^(kx), by setting sliders on an interactive graph.
DESCRIPTION: Starting from f(x) = e^(`coeff_x` x), the student works with three JSXGraph boards, each drawing a red curve and its equation live from two integer sliders: (a) reflection in the x-axis, set a and b in a·e^(bx); (b) shift `shift` units down, set the exponent coefficient (slider named n) and c in e^(nx) + c; (c) reflection in the x-axis and then in the y-axis, set a and b in a·e^(bx). There are no visible boxes: each slider writes into a hidden algebraic input.
STRUCTURE: Three parts shown together, six independent marks, one tree per slider: `prta`, `prtb` (a), `prtc`, `prtd` (b), `prt3`, `prt4` (c). No part depends on another.
RANDOMIZATION: `coeff_x` is an integer from 1 to 4 and `shift` an integer from 2 to 4. The sliders in (a) and (b) start one above the right value for the exponent (`coeff_x`+1) and the shift (`shift`+1), so the student has to move them.
ANSWER TESTS: (a) a = -1, b = `coeff_x`; (b) n = `coeff_x`, c = -`shift`; (c) a = -1, b = -`coeff_x`. Each is an exact match with AlgEquiv; the sliders snap to integers.
FEEDBACK: Each tree only gives 1 or 0, with no messages. The worked solution redraws the three correct graphs with their equations, on fixed, hidden sliders. Penalty 0.1 per try.
KEYWORDS: graph transformations, reflection in the x-axis and the y-axis, vertical translation, exponential functions, graph transformations, reflection, vertical shift, exponential graph, sliders, JSXGraph, translation

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
