# Starry cube

Open [index.html](index.html) alongside [main.css](main.css).

## The loader is an illustration, not a loading indicator

The second SVG in the page contains `#loader`, `#head` and `#arm` with repeating SVG motion. There is no script that starts or stops it in response to a network request. Treat it as decorative when embedding the scene, and do not expose an endless busy state to assistive technology merely because the mascot keeps moving. If reusing it for real loading, connect its visibility and the separate textual status to the actual pending task.
