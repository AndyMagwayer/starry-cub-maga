# Starry cube

Open [index.html](index.html) with [main.css](main.css) nearby.

## Preserve a visible fallback outline

The main `#cube_outline` path in [index.html](index.html) has no base `d` attribute: its geometry is supplied entirely by an SVG `<animate attributeName="d">`. Simply deleting animations to make a still illustration can therefore remove the outline instead of freezing it. In a static variant, retain a real path from a selected keyframe, then check both the front instance and its reflected use. This is separate from the easing and timing of the live animation.
