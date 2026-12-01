GOAL: (the authors' description, for now) Estimating the volume of a solid using the Midpoint Rule. Given a function \(f(x, y)\) and a rectangle in the \(xy\) plane, the student is asked to determine the coordinates of the lower and upper row of points within the rectangle, and then apply the Midpoint Rule to approximate the volume under \(f(x, y)\) within the rectangle. The student is required to evaluate the double summation and calculate the estimated volume.
Source: calculus/top/Default-for-STACK-for-Calculus/Volume-estimation-using-Midpoint-Rule.xml (not stated)

DESCRIPTION: 10 parts: (1) one algebraic box; (2) 4 algebraic boxes; (3) one algebraic box; (4) one algebraic box; (5) one algebraic box; (6) one algebraic box; (7) one algebraic box; (8) one algebraic box; (9) one algebraic box; (10) one algebraic box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1) 
(2)  (answer boxes: ans10, ans11, ans12, ans13)
(3) 
(4) 
(5) 
(6) 
(7) 
(8) 
(9) 
(10) 

RANDOMIZATION: - var_sq: integer 1..4
- var_y: integer 1..3
- power_x: integer 1..2
- power_y: integer 1..3
- length_1: -rand(5)-1
- length_2: integer 1..7
- height_1: -rand(4)-1
- height_2: integer 2..6

ANSWER TESTS: Part 1: algebraic answer box; counts as right: any equivalent form; right answer [x1,y1]
Part 2, box ans10: algebraic answer box; counts as right: any equivalent form; right answer 2*(f_2b+f_2c)
Part 2, box ans11: algebraic answer box; counts as right: any equivalent form; right answer 2*(f_3b+f_3c)
Part 2, box ans12: algebraic answer box; counts as right: any equivalent form; right answer 2*(f_4b+f_4c)
Part 2, box ans13: algebraic answer box; counts as right: any equivalent form; right answer ta9+ta10+ta11+ta12
Part 3: algebraic answer box; counts as right: any equivalent form; right answer [x2,y1]
Part 4: algebraic answer box; counts as right: any equivalent form; right answer [x3,y1]
Part 5: algebraic answer box; counts as right: any equivalent form; right answer [x4,y1]
Part 6: algebraic answer box; counts as right: any equivalent form; right answer [x1,y2]
Part 7: algebraic answer box; counts as right: any equivalent form; right answer [x2,y2]
Part 8: algebraic answer box; counts as right: any equivalent form; right answer [x3,y2]
Part 9: algebraic answer box; counts as right: any equivalent form; right answer [x4,y2]
Part 10: algebraic answer box; counts as right: any equivalent form; right answer 2*(f_1b+f_1c)

FEEDBACK: Part 2: box ans10: mistake `ta9`, scores 0; box ans10: mistake `ta11`, scores 0; box ans10: mistake `ta12`, scores 0; box ans11: mistake `ta9`, scores 0; box ans11: mistake `ta10`, scores 0; box ans11: mistake `ta12`, scores 0; box ans12: mistake `ta9`, scores 0; box ans12: mistake `ta10`, scores 0; box ans12: mistake `ta11`, scores 0
Part 10: mistake `ta10`, scores 0; mistake `ta11`, scores 0; mistake `ta12`, scores 0
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
