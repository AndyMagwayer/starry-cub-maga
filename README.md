# Starry cube

Source: [index.html](index.html) · [main.css](main.css).

## Embedding more than one copy

[index.html](index.html) uses named SVG definitions such as `cube`, `cube_outline`, `stars`, `fade`, `head` and `arm`. The fragment references connect paths, patterns and masks to those IDs. If embedding two copies inline in one document, prefix the IDs per instance and update every `href` and `url(#...)` reference together. Unlike resizing a single scene, this prevents one copy from resolving references to another. Check two independently positioned instances in a local test page.
