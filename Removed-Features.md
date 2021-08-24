# Neo CSS Removed Features
Removed features from Neo CSS kept documented for those on older versions.

## GUI Toolkit

### Box Shadows
The GUI module contained a single variable for a common CSS `box-shadow` across elements.  
It is a [theme map](#themed-variable-maps) named `$shadow`.

## Media Toolkit

### Color Scheme Queries
The media module contained a mixin for changing content on different color schemes.

- The `theme($property, $values)` sets a CSS `$property` to a [theme map's](#themed-variable-maps) `$values`.

## Themed Variable Maps
Neo CSS supported a SASS map system for multiple themes.
Supported were values for light and dark themes.  
[More about SASS maps.](https://sass-lang.com/documentation/values/maps)

An example of a theme map was found in *gui.scss* in the `$shadow` variable.
Here was its source below:

```scss
$shadow: (
    "light": 0 2px 8px palette.alpha("black", 0.25),
    "dark": 0 2px 8px palette.get("black")
);
```

The premier way to `@include` these values in styles is with the *media.scss* module [`theme()` mixin](#color-scheme-queries).

Note that alternatively, you can `@include` these values as [CSS Custom Properties (Variables)](https://developer.mozilla.org/en-US/docs/Web/CSS/--*) for an easier syntax.