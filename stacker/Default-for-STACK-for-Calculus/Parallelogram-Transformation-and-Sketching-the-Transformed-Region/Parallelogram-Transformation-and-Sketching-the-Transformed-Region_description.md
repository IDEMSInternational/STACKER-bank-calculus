GOAL: The student maps a parallelogram with sides of slope 1 and -1 under x = (v-u)/2, y = (v+u)/2 to a square in the uv-plane, giving each side's new equation and placing the corners on a graph.
DESCRIPTION: A JSXGraph sketch shows the parallelogram R with vertices (x1, y1), (x1+3, y1+3), (x1, y1+6) and (x1-3, y1+3). For each of four boundary lines y = ..., given in the text, the student types the value it maps to: u = (box 1), v = (box 2), u = (box 3), v = (box 4). They then drag four points on a second graph to the corners of the image region. The points snap to 0.5 and are stored in hidden boxes `ans5` to `ans8`.
STRUCTURE: There are five parts, shown together. `prt1` to `prt4` mark the four constants, and `prt5` marks the four dragged corners as a set, in any order.
RANDOMIZATION: `x_1` and `y_1` are drawn from -3 to 3. The starting positions of the draggable points (`ax1` to `ay4`) are drawn from -4 to 2.
ANSWER TESTS: Each constant is the intercept of its line, by algebraic equivalence. The four corners must equal [`ta1`,`ta2`], [`ta3`,`ta2`], [`ta1`,`ta4`] and [`ta3`,`ta4`] as a set.
FEEDBACK: A constant with the wrong sign gets 0 and a "wrong sign" message. The worked solution substitutes the transformation into each line, gets u or v equal to the intercept, and draws the transformed region.
KEYWORDS: change of variables; transformations of plane regions; equations of straight lines, change of variables, transformation, parallelogram, uv-plane, region mapping, boundary lines, rectangle, JSXGraph

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
