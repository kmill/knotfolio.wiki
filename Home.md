KnotFolio is a browser-based program for drawing and manipulating topological knots and links.  To use it, all you need to do is go to https://kmill.github.io/knotfolio/ with a sufficiently recent web browser (it has been tested with Chrome and Firefox).

# How to use

The program is organized in terms of _toolboxes_, which are editing modes that operate on specific formats of knot diagrams.  Each editing operation is undoable via the undo interface:
![Undo area](https://raw.githubusercontent.com/kmill/knotfolio/master/wiki_img/undo_area.png)

## Toolbox: Painting

The painting toolbox is the mode the program starts out in.  One way to input a knot is to draw in the canvas area then click "Convert to diagram."  Unlike other programs for drawing knots, this is just a paint program (no vector graphics!), which gives some flexibility.

Tools:
* _Pencil_.  Clicking and dragging draws a line with the current pencil color.  The pencil mode determines what happens when the line crosses a previously drawn line.
* _Eraser_.  Draws a thick white line, which erases whatever is present. _Shortcut: right click to erase._

Pencil modes:
* _Go over_.  The drawn line has a white border, which has the effect of drawing over-crossings in the traditional way.
* _Go under_.  The drawn line avoids drawing near previously drawn lines, giving the effect of drawing under-crossings in the traditional way.  _Shortcut: hold shift while drawing._
* _Go through_.  Just draws a line without any regard for context.  This is sometimes useful for touching things up.

**Tip:** Do not worry about closing things up perfectly.  The algorithms in "Convert to diagram" usually figure out what you meant.

Pencil colors are for links with colored components.  Components can be recolored later in the diagrams toolbox.

Filters:
* _Clean up_. Performs morphological thinning, which is the first step "Convert to diagram" goes through to understand the image.  This can be useful for seeing what the program sees.
* _Thin/thicken_. These are not particularly useful, but they either add or remove a 1 pixel border around everything.

### Convert to diagram

Here is what the "Convert to diagram" button does:
1. The image is morphologically thinned, which reduces each component to a 1-pixel-thick skeleton. This operation tries to keep the length of each component mostly intact, but it does remove 1 pixel from the ends each time.
2. Spurs and negligible components are removed.  This is currently set to anything that is at most 5 pixels long.
3. If there are any junctions, then the program will mark these and stop processing.
4. Now the image is a collection of 1-pixel-thick embedded curves.  Arc endpoints are detected.
5. Arc endpoints are matched up with straight-line segments, using a heuristic that prefers short segments that cross the rest of the diagram.  Then it ensures stability of the assignment, taking pairs of segments and checking if any of the other two possible assignments might be better.
6. If any of these line segments intersect (or if any are coincident with the arcs of the diagram), then the program will mark the intersection points and stop processing.
7. The data of the curves and the line segments are combined to create a planar graph, and the program switches to the diagrams toolbox.

When there are errors, the program marks them with red disks.  These do not need to be erased before clicking "Convert to diagram" again.

**Tip:** Sometimes the error is that a spur was a little too long.  Since 1 pixel is removed from endpoints each time, you might be able to just click "Convert to diagram" again.

**Tip:** Morphological thinning preserves the homotopy type of each region.  This means any small 1 pixel holes in a line are going to cause the program to mark the junctions they will create as errors.  Usually, you can just erase the offending region and click "Convert to diagram" (no need to redraw the line).