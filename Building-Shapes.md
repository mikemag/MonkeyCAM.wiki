# Creating Shapes
Shapes are formed one of four ways within MonkeyCam:
* Basic geometry: given the parameters for a line, arc, ellipse, or [Bezier curve](https://en.wikipedia.org/wiki/B%C3%A9zier_curve) generate a path of 2D points. 
* Offsetting: given an existing path, grow or shrink the path by a fixed offset.
* Clipping: given two existing paths, apply common boolean operations like and, or, not, xor, etc.
* Deforming: given an existing path in 2D space, define it's Z coordinates based on another path to turn it into a 3D path.

Everything MonkeyCAM does is based on these four simple operations. 

## Basic Geometry





***
# Note for later
* The coordinate space for boards. Where is 0, 0, 0? 
