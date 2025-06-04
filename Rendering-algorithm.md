These two images show two common screen orientations.

![image](https://github.com/user-attachments/assets/d95985e7-d9ee-49e8-b4bc-d9f4fe592389)
![image](https://github.com/user-attachments/assets/5c3ce7a9-07fc-4239-87a3-72062cbb33c3)

- The green diamond represents the frog.
- The dotted circle around it represents the search range.
- The box then represents the screen bounds.
- The orange diamond represents the screen coordinate root (aka the camera).
- Finally, the dashed circle represents the render range.

<!-- In the game, the screen is centered around the frog, which can jump to nearby lily pads. However, the frog’s jumping range is limited by a predefined value called `SEARCH_RANGE`. To ensure the frog's reachable area remains visible, the screen is scaled to focus on this region, extending its coverage by an additional 20%. This measurement is expressed in game virtual coordinate units (`u`). To maintain proportional visibility, this value is mapped to the smaller of the two screen dimensions, ensuring that the reachable area is always fully onscreen. Since screen dimensions are measured in pixels (`px`), this mapping results in a conversion ratio between `u` and `px`, termed `SCALE`. Using `SCALE`, the position of the screen's top-left corner in the game world can be computed. Additionally, the `RENDER_RANGE` is determined by calculating the distance between the frog and this corner, plus an extra 20%. To optimize rendering performance and minimize `drawImage` calls, only entities within `RENDER_RANGE` of the frog are drawn, reducing unnecessary rendering operations and improving efficiency.

Entities' graphics consist of layers. Each layer is an image with a `cx` and `cy` representing the center of the image. The center of the image must be drawn at the `x` and `y` position of the entity. -->