# Themed Variable Maps
SASS variables can be defined using SASS maps, to support multiple themes.
Currently supported are values for light and dark themes.  
[More about SASS maps.](https://sass-lang.com/documentation/values/maps)

An example of a theme map can be found in *gui.scss* in the `$shadow` variable.
Here is its source below:

```scss
$shadow: (
    "light": 0 2px 8px palette.alpha("black", 0.25),
    "dark": 0 2px 8px palette.get("black")
) !default;
```

The premier way to `@include` these values in styles is with the *media.scss* module [`theme()` mixin](Media-Toolkit#color-scheme-queries).

Note that alternatively, you can `@include` these values as [CSS Custom Properties (Variables)](https://developer.mozilla.org/en-US/docs/Web/CSS/--*) for an easier syntax.