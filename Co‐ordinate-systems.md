The game is made of three types of coordinates, which are used in various places:
- Screen coordinates (`px`) are the position on the canvas where an entity's graphics are drawn. The `(0,0)` is centered around the top-left of the canvas. They are used in `CanvasRenderingContext2D` calls to place graphics onscreen.
- Graphic coordinates are the internal coordinate system for `<img>` elements. For SVG images, they are relative to the defined `viewBox`. They are used to rotate and scale the graphic around a point on the image (e.g. the center of the frog's body when it's sitting or when it's jumping).
- Game coordinates (`u`) are the virtual coordinates used internally by the game engine. They're an arbitrary value originally decided by the DPI on my Chromebook.

There are two operations that require conversion between coordinate types:
1. The simpler operation is responding to clicks. This involves a conversion of Screen -> Game to find where in-game the click happened.
2. The more complex operation is rendering entities. This first involves a conversion of Game -> Screen to work out where to place things onscreen. Then a conversion of Graphic -> Screen to draw those things correctly.


