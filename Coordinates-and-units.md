# General
* All coordinates are specified as (X,Y,Z). Z may be omitted when discussing 2D shapes.

# Coordinate system for boards
* Boards are laid out with (0,0) at the center of the nose of the board, with the board extending towards the right (positive X.) So a 168cm board has the nose center at (0,0) and the tail center at (168,0).
* The Y axis is always the centerline of the board. 
* There will be references to the "upper half" and "lower half" of the board. The upper half is the portion with positive Y and the lower half is the portion with negative Y.

# English and Metric measurements
English and metric measurements may be mixed freely when talking and writing about MonkeyCAM, but as of v4.0.3 there are restrictions on the inputs and outputs:

* Board definitions (passed via `--board`) must all be in centimeters.
* Machine definitions (passed via `--machine`) must all be in inches. 
* All G-Code outputs are in inches.

Issue https://github.com/mikemag/MonkeyCAM/issues/7 tracks improving the madness and allowing all of these to be options. Why the madness? Because the original author of MonkeyCAM, https://github.com/mikemag, learned machining in English units and really relates to thicknesses of materials in inches. And of course skis and snowboard dimensions are standardized on metric, thus a bit of a mix.



# TODO
* MCFixed: why no floating point, implications on precision (or the lack thereof), stability, etc.
* Functions for conversion, where to use.
