# Starry cube

See [index.html](index.html) and [main.css](main.css) for the SVG scene and surrounding layout.

## Size the scene separately from the loader

There are two top-level visual components: the 512×512 cube scene and a separate 32×32 loader viewBox inside `.wrapper`. The CSS applies `width: 100%; height: 100%` to **every** SVG, with `.wrapper` sized to `20vh` and both components inside a flex body. When embedding only the cube, omit the wrapper or scope the sizing selectors independently. At a narrow viewport, check that the loader does not compete with the cube for horizontal space; the two viewBoxes should not be resized as if they were a single graphic.
