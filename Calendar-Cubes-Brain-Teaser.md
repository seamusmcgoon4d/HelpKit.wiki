# Question

Imagine you have two cubes. Each side of the cubes have a single-digit number on them (between 0 through 9).

Figure out which numbers should be on each cube such that you can set the cubes next to each other and use the two digits on any given sides to represent the days of the month (1 through 31). For example, if you want to represent day ¨17¨, then you'd rotate the first cube so that the side showing ¨1¨ is visible, and rotate the second cube so that the side showing ¨7¨ is visible. If you want to represent day ¨5¨, then the first cube would show ¨0¨ and the second cube would show ¨5¨.

# Solution 1

The brain-teaser trick of the question is that (*spoilers*) you need to realize that you can represent ¨6¨ and ¨9¨ with the same number since you can just flip the cube upside-down to represent the number you want.

So the faces on Cube #1 should have:
0, 1, 2, 4, 8, 6

And the faces on Cube #2 should have:
0, 1, 2, 3, 5, 7

Basically, both cubes need to have ¨0, 1, 2¨, and the other numbers can be on either cube.
