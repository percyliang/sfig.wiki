# Global Functions and Constants

* `up(x)` / `down(x)` : return x with an appropriate sign for either SVG (y = down) or Metapost (y = up)
* `importMethods(target, names)` / `importAllMethods(target)`
* `_` : ignored argument
    * Usage: `someFunction(3, 4, _)`
* `let()` : define variables in the middle of a function call
    * Usage: `let(a = 3, b = 4)`
* `cat()` : concatenate strings
* `setArrowCursor()` / `setPointerCursor()` / `resetCursor()` / `isCursorHidden()` / `hideCursor()` / `setLaserPointerCursor()`
* `identity(x)` : return x unchanged
* `isNumber(x)` / `isString(x)` / `isFunction(x)`
* `isUpperCase(x)` : check if a string is upper cased
* `smallCaps(s)` : actually converts to upper case
* `L()` / `S(x)` : utilities for logging
* `throwException(message)`
* `std(item)` : standardize the arguments
    * sfig functions that take a tree of **Blocks** are sometimes passed with `_`'s and raw strings. Remove all instances of `_`, and make sure every item is either an **Block**, a **PropertyChanger**, **AuxiliaryInfo** (dummy item), or an array of these things.
        * `null`, functions, and **Thunks** are not allowed.
        * Everything else is converted into **Text**

# PropertyChanger

* `PropertyChanger(name, operation)`
    * `@.name`
    * `@.operation = function(env)`: a function on the environment
* `pause(n)` : pause rendering here
* `showLevel(n)` : ???

# Thunk

* `Thunk()` : encapsulate a computation (Don't call this directly!)
    * `@.usedBy` : **Thunks** that use this
    * Either
        * `@.value` (primitive value)
        * `@.func` + `@.args` (lazy functions)
* `@.toString()` / `@.log(name)` / `@.exists()`
* `@.get()` : if value exists, return it; otherwise, recursively compute it and cache it
* `@.set(newValue)` : set the value to the desired value
* `@.invalidate()` : tell all **Thunks** depending on `@` that the value of `@` has been changed (and thus their cached values are no longer valid)
* `@.getOrElse(defaultValue)` / `@.getOrDie()` / `@.getNonnegativeOrDie()`
* `tconstant(value)` : create a value **Thunk**
* `tvalue(name, value)` : create a named value **Thunk**
* `tfunc(name, func, args)` : create a named function **Thunk**
* `@.orElse(x)` : return a function **Thunk** `x → (@.value != null ? @.value : x)`;
* `@.andThen(x)` : return a function **Thunk** `x → (@.value != null ? x : null)`;
* `@.charAtOrLast(i, x)` : return a function **Thunk** for finding the character at `i` of `@.value`, or the last character if `i` > length, or `x` if `@.value == null`
* `@.apply(f)` : return a function **Thunk** `f → f(@.value)`
* `@.abs()` / `@.add(x)` / `@.sub(x)` / `@.mul(x)` / `@.div(x)` / `@.min(x)` / `@.max(x)` / `@.and(x)` / `@.or(x)` / `@.not()` : return a function **Thunk** for each function
* `@.cond(a, b)` : return a function **Thunk** `(a,b) → (@.value ? a : b)`
* `@.up(x)` : return a function **Thunk** `x → @.value - x * downSign`
* `@.down(x)` : return a function **Thunk** `x → @.value + x * downSign`

# Properties

* `Properties()` : base class for all high-level objects
    * Inhirits from **Object**
    * `@.properties = {}` : mapping from a property name to a **Thunk** representing the value
    * For most classes, you can set access default **Properties** at **ClassName**`.defaults`
* `@.from(source, get)` : copy properties of `source` to `@` by either by reference (`get = false`) or by value (`get = true`)
* `@.setEnd(block)` : set `@.end` to `block`
* `@.getProperty(name)` : get the property (return a **Thunk**); create a `null` **Thunk** if the property does not exist
* `@.setProperty(name, newValue)` : set the property to a new value (either constant or **Thunk**)
* Local methods for adding properties to an object `x` of class **C**:
    * `#.addProperty(C, name, defaultValue, description)`
        * `x[name] = function()` or `function(newValue)`
    * `#.addMapProperty(C, name, defaultValue, description)`
        * `x[name] = function()` or `function(key, newValue)`
    * `#.addPairProperty(C, name, name1, name2, defaultValue1, defaultValue2, description)` : pair of properties (usually for x and y axes)
        * `x[name] = function()` (return a pair) or `function(newValue)` (set both `value1` and `value2`) or `function(newValue1, newValue2)`
        * `x[name1] = function()` or `function(newValue1)`
        * `x[name2] = function()` or `function(newValue2)`
    * `#.addDerivedProperty(C, name, func, argNames, description)` : read-only property which are available only after rendering
        * `x[name] = function()`
    * `#.removeProperty(C, name)`

# Animate

* `Animate()` : stores the animation properties
    * Inhirits from **Properties**
* `@.duration(~) = '1s'`
* `@.{x|y}shift(~)` / `@.{x|y}scale(~)`
* `@.shiftBy(dx, dy)` / `@.xshiftBy(dx)` / `@.yshiftBy(dy)` : also take care of the sign
* `@.rotate(~)` : number of degrees to rotate clockwise
* `@.{x|y}rotatePivot(~)` : rotate around this point
* `@.{x|y}skew(~)` : skew this number of degrees
* `@.{stroke|fill}Color(~)` / `@.{stroke|fill}Opacity(~)` / `@.strokeWidth(~)`

# Block

* `Block()` : basic unit of a display object
    * Inhirits from **Properties**
    * It is a tree of function calls which is rendered to produce SVG DOM elements.
    * It has 2 stages:
        1. construction and setting of properties.
        2. rendering: sets initDependencies/children, elem/rendering properties, state (if root)
    * `@.elem` : the rendered element
    * `@.animate` : an **Animate** object
        * `@.animate.end == @`
    * `@.initDependencies` : list of initial dependencies; these should be rendered first before children
    * `@.children` : list of **Block**s
    * `@.parent` : parent **Block** (can be `null`)
    * `@.env` : environment; properties might change for children via **PropertyChanger**s
        * `@.env.showLevel`
    * `@.state` : state for the root **Block**
        * `@.state.animateBlocks = []` / `@.state.showBlocks = []` / `@.state.hideBlocks = []`
* `@.getRoot()` : return the root **Block** (slide)
* `@.resetRender()` : go back to stage 1 by removing all rendering information
* `@.ensureRendered()` : throw an error if `@` is not rendered yet
* `@.addInitDependency(item)` : add an initial dependency (a **Block**)
* `@.addChild(item)` : add a child (a **Block** or a **PropertyChanger**)
* `@.mimic(source)` : take some of the salient properties from `source`
* `@.closeAppendices()` : for all children, recursively take their appendices and add them as children. The appendix feature allows one to add content locally and have it show up later (good for labels and dropdowns).
* `@.id(~)` : identifier of the slide
* `@.{x|y}shift(~)` / `@.{x|y}scale(~)`
* `@.shiftBy(dx, dy)` / `@.xshiftBy(dx)` / `@.yshiftBy(dy)` : also take care of the sign
* `@.rotate(~)` : number of degrees to rotate clockwise
* `@.{x|y}rotatePivot(~)` : rotate around this point
* `@.{x|y}skew(~)` : skew this number of degrees
* `@.{stroke|fill}Color(~)` / `@.{stroke|fill}Opacity(~)` / `@.strokeWidth(~)`
* `@.strokeDasharray(~)` : list of dash lengths
* `@.dashed()` : set `strokeDasharray` to `[5, 2]`
* `@.dotted()` : set `strokeDasharray` to `[1, 5]`
* `@.{show|hide}Level(~)` : levels at which the object is available
* `@.numLevels(n)` : set `hideLevel` to be `showLevel + n`
* `@.orphan(~)` : orphans do not contribute to the bounding box of its parent
* `@.{x|y}parentPivot` : pivot used by parent (the pivot for each coordinate can be -1, 0, or 1)
* `parentLeft(block)` / `parentCenter(block)` / `parentRight(block)` : set `xparentPivot` of the **Block** to -1, 0, or 1 respectively
* `@.cursor(~)` : cursor to use when mouseover
* `@.tooltip(~)` : string to display when mouseover
* `@.onClick(~)` / `@.onDblclick(~)` / `@.onMouseover(~)` / `@.onMouseout(~)` / `@.onShow(~)`
* `@.onUpdateUrlParams(~)` : for top-level objects (slides), call when URL parameters are updated
* `@.real{Dim|Width|Height}(~)` : dimensions of the actual rendered object
* `@.{leftTop|left|top}(~)` : top-left corner
* `@.right()` / `@.bottom()` / `@.{x|y}middle()` : return various coordinates
* `@.clipPoint(angle)` : return the point of where a ray from the center leaving with given angle would intersect the boundaries. (By default, assume rectangular boundaries.)
* `@.elemString()` : for debugging
* `@.setStrokeFillProperties(elem, direct)` : set the stroke and fill properties recursively
* `@.applyTransforms(state)` / `@.updateBBox(ctm)` : set this.elem to the rendered element and update all the bounding boxes recursively.
* `@.show(reverse)` / `@.hide(reverse)` / `@.toggleShowHide(reverse)`
* `@.startAnimate()` / `@.resetAnimate()` / `@.addAnimations(elem)`
* `@.updateElem()` : _[abstract]_ call this function when change properties of this **Block** and want to propagate to `@.elem`.
* `@.createChildren()` : _[abstract]_ create the children and set any remaining properties based on others
* `@.renderElem(state, callback)`: _[abstract]_ collect the `elem` of the children and construct `@.elem`
* `@.postRender(state)`
* `@.addToLevelIndices(state)`
* `@.freeze()` : called (either manually or automatically) when we're done setting properties
* `@.render(state, callback)` : actually render the element (recursively calls `renderElem` and `postRender`)
* `@.toString(recurse)` / `@.log(indent)`
* `@.setPointerWhenMouseOver()`
* `@.linkToUrl(url)` / `@.linkToInternal(prez, slideId, level)` / `@.linkToExternal(name, slideId, level, extraUrlParams)`
* `divSetPointerWhenMouseOver(div)` / `divLinkToInternal(div, prez, slideId, level)` : same as `linkTo...` but for divs

# Text

* `Text()`
    * Inhirits from **Block**
* `@.content(~)` : string to be displayed
* `@.font(~)` / `@.fontSize(~)`
* `@.width(~)` : affects wrapping (default: slide width)
* `@.bulleted(~)` : whether to prepend a bullet
* `@.language(~)` : what language (e.g., chinese, arabic, etc.) for Metapost
* `@.autowrap(~)` : whether to autowrap text at the specified width
* `@.scaleFont(s)` : make font smaller by a factor of `s`, but keep the width the same
* `text(content)` / `bulletedText(content)` / `nowrapText(content)` / `chineseText(content)` / `arabicText(content)`

# TextBox

* `TextBox()`
    * Inhirits from **Block**
* `@.focusFunc()`: return a function that can be used alone to give focus to the textbox
* `@.focus()`: give focus to the textbox
* `@.content(~)` : string to be displayed
* `@.selection{Start,End}(~)` : where the selection is
* `@.multiline(~)` : whether to use textarea (rather than input text)
* `@.fontSize(~)`
* `@.onChange(~)` : function to call when the content changes
* `@.onEnter(~)` : function to call when enter is pressed
* `@.{size|numCols|numRows}(~)` : size of the text box
* `textBox()`

# Raw

* `Raw()` : raw SVG DOM element
    * Inhirits from **Block**
* `stringToElem(str)` : create SVG from the given code string
* `@.content(~)` : DOM element
* `rawAddHtml(width, height, addTo)` : create a new HTML `<div>` of desired size, then call the function `addTo` on it
* `rawAddSvg(addTo)` : create a new SVG `<g>`, then call the function `addTo` on it
* `raw(content)`: create a raw element with the given content
* `nil()` : create an empty SVG `<g>` (as a placeholder)
    * In metapost, `nil()` creates a circle of radius 0.

# Image

* `Image()`
    * Inhirits from **Block**
* `@.href(~)` : URL of the image to be loaded
* `@.{dim|width|height}(~)` : dimensions of bounding box (optionally specify any/none of the values to override)
* `@.computeDesiredDim(origWidth, origHeight)`: given the original width/height of image and information about the desired width/height specified on this Image, return the actual width/height to use
* `image(href)`

# Ellipse

* `Ellipse()`
    * Inhirits from **Block**
* `@.{x|y}radius(~)`
* `@.clipPoint(angle)` : return the clip point when drawing arrows between shapes
* `ellipse(rx, ry)` / `circle(r)`

# ArrowHead

* `ArrowHead()` : a triangle which is oriented
    * Inhirits from **Block**
* `@.{x|y}tip(~)` : tip of the arrow
* `@.angle(~)` : orientation of the arrow
* `@.{dim|width|height}(~)` : size of the arrow

# Line

* `Line()` : a line segment connecting two points or **Block**s with clipping
    * Inhirits from **Block**
* `@.{p|x|y}1(~)` : starting point
* `@.{p|x|y}2(~)` : ending point
* `@.b1(~)` : starting **Block**
* `@.b2(~)` : ending **Block**
* `@.shrink{1|2}(~)` : shink length of line by this amount
* `@.angle1(~)` : starting angle
* `@.angle2(~)` : ending angle
* `@.curve(~)` : distance to curve the line (specifies a quadratic Bezier curve)
* `@.ctrl{p|x|y}1(~)` : first control point
* `@.ctrl{p|x|y}2(~)` : second control point
* `@.real{p|x|y}1(~)` : rendered starting point
* `@.real{p|x|y}2(~)` : rendered ending point
* `@.realAngle1(~)` : rendered starting angle
* `@.realAngle2(~)` : rendered ending angle
* `@.labelDist(~)` : how far to put the label
* `@.{p|x|y}label(~)` : after rendering, where to put the center of the label
* `@.arg1(arg)` / `@.arg2(arg)` : specify the starting and ending. The argument `arg` must be either a point `[x,y]` or a **Block**
* `line(arg1, arg2)`

# DecoratedLine

* `DecoratedLine()` : decorate **Line** with arrow heads and labels
    * Inhirits from **Block**
    * `@.line` : the line to decorate
* `@.drawArrow{1|2}(~)` : whether to draw an arrow at the two ends of the line
* `@.label(~)` : label to draw
* `decoratedLine(arg1, arg2)`
* `arrow(arg1, arg2)` / `doubleArrow(arg1, arg2)`
* `leftArrow(n)` / `rightArrow(n)` / `upArrow(n)` / `downArrow(n)` / `leftRightArrow(n)` / `upDownArrow(n)` : create an arrow of length `n` starting at (0,0)

# Poly

* `Poly()` : sequence of segments
    * Inhirits from **Block**
* `@.getPoints()` : return an array of points with all **Thunk**s evaluated to real numbers
* `@.points(~)` : array of points
* `@.closed(~)` : whether to close the polygon
* `polyline()` / `polygon()`
* `eqTriangle(side)` : create a equilateral triangle
* `xline(length)` / `yline(length)` : create a line
* `xspace(length)` / `yspace(length)` : create an invisible line (for spacing)

# Rect

* `Rect()`
    * Inhirits from **Block**
* `@.{dim|width|height}(~)`
* `@.{x|y}round(~)`
* `rect(width, height)` / `square(width)`

# Wrap

* `Wrap()` : light wrapper around an object. Allow us to modify the properties (e.g., shifting, scaling) without interferring with the properties of the underlying object
* `@.resetContent(content)` : change the content (equivalent to `@.content(content)`)
* `@.content(~)` : what to draw
* `wrap(block)`

# Transform

* `Transform(content)` : takes an object and transforms its position/size
    * Inhirits from **Block**
    * Can do it in a way that depends on the position/size of the object
    * Scale so that width is a certain value (if height not specified, scale as well to keep same aspect ratio)
    * Transforms are separate from the object because we need to first render it to access its position and size
    * `@.content` : the **Block** to transform
* `@.home()` : use the pivot (-1,-1)
* `@.center()` : use the pivot (0,0)
* `@.{x|y}pivot(~)` : relative scaling (between [-1,1]) determines position of each child.  Make each of these positions coincide at (0,0).
* `@.{dim|width|height}(~)` : Absolute dimensions to resize object to.
* `transform(content)` : wrap `content` with **Transform**
* `home(content)` : wrap `content` with **Transform** with pivot (-1,-1)
* `center(content)` : wrap `content` with **Transform** with pivot (0,0)

# Overlay

* `Overlay(items)` : a group of objects rendered on top of each other
    * Inhirits from **Block**
    * `@.items` : array of objects to overlay
* `@.center()` : set the pivot to (0,0)
* `@.{x|y}pivot(~)` : relative scaling (between [-1,1]) determines position of each child.  Make each of these positions coincide at (0,0).
* `overlay()` : create an **Overlay** with `arguments` as the item list

# Frame

* `Frame(content)`: place content on a rectangular background whose dimensions are determined based on content
    * Inhirits from **Block**
    * `@.content` : the content
        * `@.content.end` will be set to this **Frame**
    * `@.bg` : the background **Rect**
        * `@.bg.end` will be set to this **Frame**
    * `@.titleBlock` : a **Wrap** containing the title text
* `@.center()` : set the pivot to (0,0)
* `@.{x|y}pivot(~)` : relative scaling (between [-1,1]) determines position of each child.  Make each of these positions coincide.
* `@.{x|y}padding(~)` : amount of space to put around the object
* `@.title(~)` : title to put on the border
* `@.titleIndent(~)` : horizontal space between frame and start of title
* `frame(block)`
* `opaquebg(block, color)` : create a **Frame** with the specified background color, or the default background color if `color` is not specified

# Table

* `Table(contents)`
    * Inhirits from **Block**
    * `contents` must be a 1D or 2D array. Each array item must be a **Block** or a **PropertyChanger**. (Only **Block**s count toward the number of cells.)
    * `@.items` : flattened version of the contents
    * `@.cells` : a 2D array version of the contents
    * `@.numCols` / `@.numRows`
* `@.center()` : change the justification to (c,c)
* `@.xcenter()` : change the x justification to c
* `@.ycenter()` : change the y justification to c
* `@.{x|y}justify(~)` : justification string: l (left), c (center), or r (right)
* `@.{x|y}margin(~)` : Amount of space between rows/columns
* `@.cell{Dim|Width|Height}(~)` : Set the dimensions of cells
* `@.{dim|width|height}(~)` : Set the overall dimensions
* `table()` : create a **Table**. Each argument is a row
* `xtable()` : create a horizontal **Table**. Each argument is a cell
* `ytable()` : create a vertical **Table**. Each argument is a cell

# Slide

* `Slide(contents)`
    * Inhirits from **Block**
    * `@.contents` : array of items
    * `@.body` : a `ytable` with each item = item of `@.contents`
        * `@.body.end` will be set to this **Slide**

```
       +                   +
 title | titleHeight       |
       +                   |
       | titleSpacing      | height
 ------+---------------+   |
 body  | ...           |   |
       | bodySpacing   |   |
       | ...           | bodyHeight
       | bodySpacing   |   |
       | ...           |   |
       +               +   +
```

* `@.title(~)` : title string to show at top of slide
* `@.titleHeight(~)` : how much vertical space the title should take up
* `@.titleSpacing(~)` : vertical distance between title and body
* `@.titleScale(~)` : how much to scale the title up by
* `@.titleColor(~)`
* `@.leftHeader(~)` / `@.rightHeader(~)` / `@.leftFooter(~)` / `@.rightFooter(~)` : string to put in slide corners
* `@.{header|footer}padding(~)` : amount of space between border and header/footer
* `@.headerScale(~)` / `@.footerScale(~)` : scale for header/footer
* `@.bodySpacing(~)` : how much space to put between rows in the body
* `@.bodyFrac(~)` : how much height of the body to use
* `@.borderWidth(~)` : put a border with this thickness around the slide
* `@.{dim|width|height}(~)` : absolute dimensions of the entire slide
* `@.{xpadding|leftPadding|rightPadding}(~)` : horizontal space to put between border and content
* `@.{ypadding|topPadding|bottomPadding}(~)` : vertical space to put between border and content
* `@.innerWidth()` / `@.innerHeight()` / `@.bodyHeight()` : _[read-only]_ dimensions minus padding
* `@.notes(~)` : identifier of the slide
* `@.showHelp(~)` : whether to show help
* `@.showIndex(~)` : whether to show slide indices (page numbers)
* `@.extra(~)` : object to overlay on top of the slide
* `slide(title, ...)`
    * If `title` is `null`, then don't allocate any space for the title
* `explain(button, explanation, options)` : return an element which looks like `button`, but when pressed will toggle display of `explanation` under it.

# Presentation

* `Presentation(options)` : manages the rendering of **Block**s to SVGs
    * Inhirits from **Object**
    * `@.slides` : array of slides
* `@.addSlide(slide)` : add a new slide, which must be a **Block**
* `#.newState()` : ???
* `@.distanceToNeighboringSlide(dir)` : return the integer `dir` if we can move in that direction; otherwise return 0.
* `@.showNextSlide(firstLevel, callback)` / `@.showPrevSlide(firstLevel, callback)` : go to the next/previous slide and call `callback()`. If `firstLevel` is true, then show the first level; otherwise, show the highest level. Internally this function calls `@.setSlideIndex(slideIndex, callback)`
* `@.registerKey(description, keys, func)` : register a keyboard shortcut
* `@.initKeys()` : initialize the keyboard shortcuts
* `@.getHelpBlock()` : return a **Block** showing the help message
* `@.readyForSlideShowKey()` : return `true` if the presentation is ready for accepting keyboard shortcuts
* `@.processKey(key, callback)`
* `@.goThroughAllSlides(callback)` : render all the slides
* `@.setSlideIndex(slideIndex, callback)` : go to the specified slide and then call `callback()`
* `@.currMaxLevel()` : get the highest level of the current slide
* `@.setLevel(targetLevel)`
* `@.slideIdToSlideIndex(slideId)`
* `@.setSlideIdAndLevel(slideId, level, callback)`
* `@.setSlideIndexAndLevel(slideIndex, level, callback)`
* `@.updateUrlParams()`
* `@.setSlideIndexAndLevelFromUrlParams(params, callback)` : called when the page initially loads
* `@.run(callback)`
* `@.displayOutline(container, callback)`
* `@.displayPrinterFriendly(container, callback)`
* `@.displaySlideShow(container, callback)`
* `@.refresh(callback)`
* `@.serialize()`
* `@.writePdf()`
* `presentation(rootBlock, container)`

# Main Entry Point for sfig

* `latexMacro(name, arity, body)` : define a new LaTeX macro
* `{|red|blue|green|purple|brown|darkblue|orange|black|white}{|bold|italics}(x)` : change the font color or style of `x`
* `tt(s)` : equivalent to `'<tt>' + s + '</tt>'`
* `sc(x)` : equivalent to `<span style="font-variant:small-caps">' + x + '</span>'`
* `readFile(path)`
    * This requires cross origin scripting. Google Chrome must use one of these:
        * `google-chrome --allow-file-access-from-files`
        * `google-chrome --disable-web-security`
* `includeLatex(path)`
* `parseLatex(line)`
* `#.includeScript(src)`
* `#.includeStylesheet(href)`
* `getInternalDir()`
* `initialize()`
* `#.initMathJax(scriptLocation, fallbackScriptLocation)`
* `#.currPresentationName()`
* `#.goToPresentation(name, slideId, level, newWindow, extraUrlParams)`
* `figure(block, container)` : create a figure from `block` and render it into `container`
* `includeFileFromArgs()` : include another file
