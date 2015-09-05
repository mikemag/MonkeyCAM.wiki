# Creating Shapes
Shapes are formed one of four ways within MonkeyCam:
* **Basic geometry**: given the parameters for a line, arc, ellipse, or [Bezier curve](https://en.wikipedia.org/wiki/B%C3%A9zier_curve) generate a path of 2D points. 
* **Offsetting**: given an existing path, grow or shrink the path by a fixed offset.
* **Clipping**: given two existing paths, apply common boolean operations like and, or, not, xor, etc.
* **Deforming**: given an existing path in 2D space, define it's Z coordinates based on another path to turn it into a 3D path.

Everything MonkeyCAM does is based on these four simple operations. 

## Basic Geometry
Let's say we want to generate a arc to represent the sidecut of a snowboard with an effective edge of 136cm and a radius of 10m. How do we generate the points along this arc, and where do we put them? 

For now, assume that we'll start the sidecut at (0,0) and end it at (136,0). We know where the center of the board is (in this case, at x=68). There is a simple equation for finding the depth of a chord of a circle: [depth = radius - sqrt(radius^2 - (length^2 / 4))](http://www.wolframalpha.com/input/?i=1000-sqrt%281000%5E2-%28136%5E2%2F4%29%29) = 2.315 for this case, so the center point of the sidecut of the board is at (68, 2.315). Now we have three points, and we can [find the equation of a circle thru three points](https://www.youtube.com/watch?v=IGABpArcry4) (see [the `Circle` class](https://github.com/mikemag/MonkeyCAM/blob/master/util/basic-math.cpp#L68-L93)), and from there we can find the start and end angles of just the arc we need, and now you have the [`ArcPath` class](https://github.com/mikemag/MonkeyCAM/blob/master/core/arc-path.cpp#L23) which creates a `ArcPath` of 100 `Point` representing the arc of our sidecut. 

An `ArcPath` object is constructed with three 2D points and a direction (clockwise or counterclockwise). It inherits from `Path` which is pretty much just a `std::vector<Point>`, and on construction it sweeps out 100 points to represent the arc thru the three given points, and makes those points available for later use. 

The following basic geometry paths are available:
* `Path`: holds a sequence of any points.
* `ArcPath`: see above.
* `EllipsePath`: a half of an ellipse.
* `BezierPath`: a Bezier Curve between two points, with two control points.

### Bezier Curves
[Bezier Curves](https://en.wikipedia.org/wiki/B%C3%A9zier_curve) deserve a bit of explanation. 

***
# Note for later
* The coordinate space for boards. Where is 0, 0, 0? 
