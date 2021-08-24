# Neo CSS Media Toolkit
Neo CSS includes a *media.scss* toolkit for updating CSS on different media conditions.

## Breakpoint Media Queries
The media module contains four configurable breakpoint variables for CSS stretching across the viewport, each with a corresponding mixin of the same name (minus `$`):

- `$tiny` for smartwatch devices.
- `$small` for smartphone devices.
- `$medium` for tablet devices.
- `$large` for desktop devices.

## Viewport Media Queries
The media module contains a single mixin to scale CSS across the viewport.

- The `viewport($properties, $tiny, $small, $medium, $large)` mixin scales properties throughout the viewport.

## Accessibility Queries
The media module contains a single mixin for accessibility.

- The `reduced-motion` mixin is activated when the user has requested less motion.

## Color Scheme Queries
The media module contains two mixins for changing content on different color schemes.

- The `light` and `dark` mixins are activated when the user has requested a light or dark color scheme.