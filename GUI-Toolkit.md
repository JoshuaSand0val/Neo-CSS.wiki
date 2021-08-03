# Neo CSS GUI Toolkit
Neo CSS comes with the *gui.scss* toolkit which contains many configurable variables that can assist in creating user-interfaces.

## Border Radius
The GUI module contains four standard and configurable variables for CSS `border-radius` sizes. Here are the variable names:

1. `$radius-tiny`.
2. `$radius-small`.
3. `$radius-medium`.
4. `$radius-large`.

## Z-Index Positions
In application UI design, you will need to manage views on a Z-plane.  
The GUI module includes seven configurable variables for this:

- The `$z-dropdown` variable is the CSS `z-index` position for overlaid dropdown menus.
- The `$z-sticky` variable is used for "sticky" elements. As an example: site navigation headers that fix themselves after page scroll.
- The `$z-fixed` variable is useful for fixing elements to the screen, that do not necessarily require user interaction. For example: a floated picture-in-picture video view.
- The `$z-modal-backdrop` and `$z-modal` variables are designed to be used in conjunction with each other. A modal is a fixed element on screen that removes the user's control from the main view. For example: a fixed navigation side view list.
- The `$z-popover` variable is used for pop-ups or popovers. For example: a temporary options list on top of a select menu.
- The `$z-tooltip` is used for systems with cursor input. They are used for context details when hovering over much of anything.

## Box Shadows:
The GUI module currently contains a single (deprecated) variable for a common CSS `box-shadow` across elements. It is a [theme map](Themed-Variable-Maps) named `$shadow`.

## Safe Areas:
Many modern devices, smart-phones in particular, have oddly shaped displays.
CSS actually has a way to optimize for these with environment variables.  
The GUI module provides five shorthands for these:

- The `$safe-top`, `$safe-right`, `$safe-bottom` and `$safe-left` configurable variables each correspond to one edge of the viewport.
- The `$safe` variable is a shorthand for all viewport edges in the following order: top; right; bottom; left.

Note: Before using any of these safe-area variables, make sure to add the following code to your viewport `<meta>` tag in HTML: `viewport-fit=cover`.