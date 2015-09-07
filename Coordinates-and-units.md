# General
* All coordinates are specified as (X,Y,Z). Z may be omitted when discussing 2D shapes.

# Coordinate system for boards
* Boards are laid out with (0,0) at the center of the nose of the board, with the board extending towards the right (positive X.) So a 168cm board has the nose center at (0,0) and the tail center at (168,0).
* The Y axis is always the centerline of the board. 
* There will be references to the "upper half" and "lower half" of the board. The upper half is the portion with positive Y and the lower half is the portion with negative Y.

# TODO
* MCFixed: why no floating point, implications on precision (or the lack thereof), stability, etc.
* Mixing English and Metric measurements and values. That's just how I roll. We should always accept english as input and parameters where desired, but all units internally are metric. Output again should be as desired, though I think I only have English implemented right now.
* Functions for conversion, where to use.

