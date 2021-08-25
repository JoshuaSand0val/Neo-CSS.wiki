# Neo CSS Text Toolkit
Neo CSS contains the *text.scss* toolkit for building responsive typography.

## Text Defaults
The text toolkit contains many configurable variables that assist in building typography.

### Font-Family Variables
Currently there are three variables for controlling text font:

- The `$font` variable is the baseline font for all elements.
- The `$font-heading` variable is the global font for headings.
- The `$font-mono` variable is the global monospace font.

### Font-Weight Variables
Currently there are four variables for adjusting font weight:

- The `$weight` variable is the baseline weight.
- The `$weight-thin` variable is for thin text.
- The `$weight-bold` variable is for bold text. 
- The `$weight-heavy` variable is for heavy (bolder) text.

### Line-Height Variables
Currently there are two variables for setting CSS `line-height`:

- The `$line-height` variable is the global CSS `line-height`.
- The `$line-height-heading` variable is specific for headings (`h1` through `h6`).

## Typography Scaling
The text toolkit comes with a sizing scale function, and two mixins, based upon two configurable variables: `$font-size` and `$font-size-ratio`.

- The `size($step)` function for a single CSS property.
- The `size($properties, $step)` mixin for multiple properties.
- The `size-viewport($properties, $tiny, $small, $medium, $large)` mixin to scale properties throughout the viewport.