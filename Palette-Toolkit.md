# Neo CSS Palette Toolkit
Neo CSS comes with an easy to understand *palette.scss* toolkit to generate accessible text and icon colors from within a single configurable color `$palette` map. Optionally, a `$colors` list is also available for looping by name.

The current available colors are "white", "black", "gray", "red", "orange", "yellow",
"brown", "green", "blue", "teal", "cyan", "purple", "indigo" and "pink".

## Fetching Palette Colors
Colors are not useful if you cannot access them in the first place.  
For this, the palette module includes two functions:

- The `get($color)` function fetches `$color` by name, else it returns the `$color` as is.
- The `alpha($color, $alpha)` function is a shorthand that takes a `$color` by name and applies an `$alpha` transparency to it.

Note: All functions and mixins in the palette module that have a color parameter automatically call `get()` for you.

## Manipulating Palette Colors
There are instances where you will need to alter a color's appearance.  
For this, the palette module includes three functions:

- The `tint($color, $perc)` function tints (lightens) `$color` by a percentage (`$perc`).
- The `shade($color, $perc)` function shades (darkens) `$color` by a percentage (`$perc`).
- The `tone($color, $perc)` function tones (grays) `$color` by a percentage (`$perc`).

## Generating Accessible Colors
In order to comply with web accessibility standards, you will need a way to generate accessible colors.  
For this, the palette module includes three functions:

- The `accessible($color1, $color2, $ratio)` function raises `$color1` to the desired contrast `$ratio` on `$color2`.
- The `text()` function is a alias of `accessible()`, except the `$ratio` parameter is configured by a predefined `$contrast-text-ratio` variable matching the WCAG text contrast requirement of 4.5.
- The `step($color, $step, $ratio)` function scales `$color` contrast by `$ratio`, `$step` number of times. The `$ratio` parameter is configurable by the predefined `$contrast-step-ratio` variable.

## Calculating Accessible Colors
In order to create accessible colors in the first place, the palette module requires a few helper functions to assist.  
For this, the palette module includes two functions:

- The `luminance($color)` function takes a `$color` and calculates its relative luminance.
- The `contrast($color1, $color2)` function calculates the color contrast ratio between `$color1` and `$color2`. The returned value is anywhere from **1** to **21**.