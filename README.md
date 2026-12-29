# Starry cube

Source: [index.html](index.html) · [main.css](main.css).

## Shooting-star interpolation

Both shooting-star `d` animations specify `keySplines`, but unlike the cube outline and twinkling-star definitions, neither sets `calcMode="spline"`. SVG's default interpolation is linear for these path animations; the spline controls will not produce the intended curve by themselves. When adjusting the streak motion, compare the `#star10` motion around 90–97% of its five-second cycle, with and without an explicit spline mode in a local test copy. Keep the path's four values and the three spline intervals aligned. This is a source-derived test, not a browser result.
