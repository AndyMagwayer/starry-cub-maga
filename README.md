# Starry cube

Open [index.html](index.html) with [main.css](main.css) alongside it to see the SVG scene.

## Stagger the shooting stars correctly

The two shooting-star definitions (`#star10`, `#star11`) each animate path geometry and opacity. The second group currently sets `delay="3s"` on both SVG `<animate>` elements, but SMIL animation start time uses `begin`, not `delay`. If a deliberate offset is desired, set a matching `begin="3s"` on both animations for `#star11` during implementation and inspect the first six seconds: the trail and opacity must start together. The first star uses a five-second cycle; the second uses six seconds.
