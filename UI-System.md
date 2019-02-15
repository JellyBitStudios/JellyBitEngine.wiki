### Draw:
With orthonormal projection, makes draw to screen. And combining a plane with a transform we can render UI in world.
***

### UI Editor:
In engine click one button to show the UI on screen and can modify.
***

### Animations:
Possibility of move, overlay, change texture from UI Component.
***

### Components:
* Rect: contains the position and size of UI element.
* Canvas Renderer: Can select the draw method, if on screen or in world.
* Text: Generate a texture using a font for generate text.
* Texture: link texture with rect.
* Buttons: Combination of texture and text with mouse stats, also we can link the button click with a script method.
* Bars: Control of draw life, mana, etc.
* Minimap: show the player position and other elements that we need to show at minimap, using a function to allow draw points (with color) or positioning textures. Also click with TAB expand the map on screen with alpha.
* UI Animator: allow modify UI components moving them, changing texture or interpolate alpha.