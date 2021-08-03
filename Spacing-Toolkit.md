# Neo CSS Spacing Toolkit
Neo CSS provides the *spacing.scss* toolkit with a step system for scaling CSS properties.
They can be utilized either by a function, or by a mixin:

- The `size($step)` function for a single CSS property.
- The `size($properties, $step)` mixin for multiple properties.
- The `size-viewport($properties, $tiny, $small, $medium, $large)` mixin to scale properties throughout the viewport.

The sizing scale is based upon two variables: `$scale-baseline` and `$scale-ratio`. Feel free to configure these into different values if you wish to alter the scale.

In addition, there is also the `px($value)` function for precise values.