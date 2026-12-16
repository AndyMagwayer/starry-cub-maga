# starry-cub-maga

## Reflection and color cycle

[index.html](index.html) draws the front cube and its reflection by referencing the same SVG `#cube` definition twice. The lower instance is offset and uses 30% opacity; a gradient rectangle between the two draws the fade. Each instance has its own six-second stroke animation, so changing the palette on only one will make them differ.
