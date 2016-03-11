# Graph

* `Graph(items)` : plot numerical data
    * `items` is an array of **PropertyChanger** or _trajectories_.
    * A _trajectory_ is an array of points. Each point can be:
        * a number `y` (its index is used as the x value)
        * a pair `[x, y]`
        * an object `{x:?, y:?, miny:?, maxy:?}` (`miny` and `maxy` are optional -- are they even used?)
* `@.createDataChildren()` : _[abstract]_ abstract method that creates children representing the rendering of the graph.
* `@.createChildren()` : actually draw the children
    * `@.addValueLabel(i, x, y, target)` : _[internal]_
    * `@.xvalueToCoord(value)` : _[internal]_
    * `@.yvalueToCoord(value)` : _[internal]_
* `@.trajectoryNames(~)` : trajectory names
* `@.trajectoryColors(~)` : array of colors for the trajectories
* `@.{x|y}minValue(~)` : minimum value that appears on graph
* `@.{x|y}maxValue(~)` : maximum value that appears on graph
* `@.{x|y}length(~)` : how long the axes are
* `@.{x|y}overshoot(~)` : extra spacing to overshoot
* `@.xrange(min, max)` : convenience function for `x{min|max}Value`
* `@.yrange(min, max)` : convenience function for `y{min|max}Value`
* `@.{x|y}tickIncludeAxis(~)` : whether to draw the tick at the axis (boolean)
* `@.{x|y}tickStartValue(~)` : start at this tick
* `@.{x|y}tickIncrValue(~)` : show a tick every this increment of value
* `@.{x|y}numTicks(~)` : number of ticks to show (not applied if tickIncrValue is specified)
* `@.{x|y}tickStyle(~)` : `null` (no ticks), `"short"` (just a tick), or `"long"` (extend over the length of the axis)
* `@.{x|y}tickColor(~)` : color of ticks
* `@.{x|y}tickLength(~)` : if tick is short, how long to make them
* `@.{x|y}expValue(~)` : print out exponentiated values (useful for log-log plots)
* `@.{x|y}roundPlaces(~)` : number of decimal places to print for tick labels
* `@.{x|y}tickLabels(~)` : use these custom tick labels instead of tickLabelFormat
* `@.{x|y}tickLabelFormat(~)` : how to render numbers (`"sci"` means _1e-6_, `"pow"` means _10^6_, `"human"` means _100K_, `"reg"` is regular up to roundPlaces, `null` is none)
* `@.{x|y}tickLabelPadding(~)` : space between ticks and label
* `@.{x|y}tickLabelScale(~)` : how small are the ticks
* `@.{x|y}axisLabel(~)` : labels of the axes
* `@.{x|y}axisLabelPadding(~)` : how much space to put between the axis label and the tick labels
* `@.{x|y}axisLabelRotate(~)` : number of degrees to rotate axis labels
* `@.{x|y}legendPivot(~)` : where to put the legend
* `@.marker(~)` : function mapping trajectory to a marker object
* `@.yvalueFunc(~)` : call this function on (trajectory index, x, y) and display result above marker.
* `@.yvaluePadding(~)` : padding between the marker or bar and the value to be displayed

# LineGraph

* `LineGraph(trajectories)` : a line graph
* `@.markerPeriod(~)` : number of points between successive markers
* `@.lineWidth(~)` : width of lines
* `@.createDataChildren()` : _[override]_
* `lineGraph()` : create a line graph. Each argument becomes a _trajectory_ (except when it is a **PropertyChanger**)

# BarGraph

* `BarGraph(trajectories)` : a bar graph
* `@.barWidth(~)` : bar width
* `@.innerBarSpacing(~)` : spacing between bars in a groups
* `@.outerBarSpacing(~)` : spacing between groups
* `@.createDataChildren()` : _[override]_
* `barGraph()` : create a bar graph. Each argument becomes a _trajectory_ (except when it is a **PropertyChanger**)

# RootedTree

* `RootedTreeBranch(edgeLabel, child)` : a tree branch containing an edge and a child
    * `@.edgeLabel`
    * `@.child`
    * `@.edge` : a **DecoratedLine**
* `rootedTreeBranch(edgeLabel, child)`
* `RootedTree(items)` : a rooted tree.
    * `items` = [head, branch_1, ..., branch_n]
    * Each node has a label, and edges with labels to children.
        * node, nodeBox
        * edgeLabel, edge (same level as parent)
    * Nodes are referenced by a pivot nodeLabel.
    * `@.branches` : an array of RootedTreeBranch. Includes information about child trees and edge labels
    * `@.childrenBlock`
    * `@.head`
    * `@.headBox` : center the head in the middle between center of the first and the last children heads
* `@.createChildren()` : actually draw the children
* `@.{x|y}margin(~)` : amount of space between siblings and parent/child.
* `@.nodePadding(~)` : amount of space inside a node
* `@.nodeBorderWidth(~)` : how thick to make node
* `@.nodeRound(~)` : how rounded are the nodes
* `@.drawArrow{1|2}(~)` : are the edges directed (up, down)?
* `@.verticalCenterEdges(~)` : for drawing parse trees, have edges converge
* `@.tail(~)` : draw this after everything
* `@.bareHead()` : make the head an empty node
* `@.rec...()` : apply any of the above function recursively
* `rootedTree()` : return a **RootedTree**. The arguments are `head`, `branch_1`, ..., `branch_n`