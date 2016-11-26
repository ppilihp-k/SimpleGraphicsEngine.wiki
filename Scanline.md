# here is a brief intruduction to scanline:<br>

1. sort the vertecies descending by their y-coordinate
2. determine, if the vertex with the middle y-coordinate is in the left of the other two or on the right
3. loop through the rows and draw, starting from the correct x-min-coordinate to the x-max-coordinate

this is almost a similar process for single lines as for triangles. because of this technique i decided to define all my polygons through triangles or lines.

[![scanLine.png](https://s17.postimg.org/8sar8a1q7/scan_Line.png)](https://postimg.org/image/9ukxqtkjf/)

the scanline indicates the row, which the algorithm is going to fill.
if u know the relative positions of the vertecies from each other, the method only has to compute the min and max column values to determine which pixels to fill with color.