## Animation
### speed
_Default value: `300`_

- Animation speed, in ms.


### easing
_Default value: `easeInOutCirc`_

- Easing method to use. 
- All built-in jQuery methods are supported, as well as those included with [jQuery Transit](http://ricostacruz.com/jquery.transit).

---

## Positioning
### margin
_Default value: `20`_

- Amount of space between the edge of the dropdown menu and browser window, in px.


### collision
_Default value: `true`_

- Whether or not to enable collision detection. 
- If enabled, the dropdown will reposition based on the amount of available space in the viewport.


### autoResize
_Default value: `200`_

- The number of ms to set the resize timer interval to. 
- This checks the amount of available space when the window changes size and resizes the dropdown if needed. 
- Set 0 to disable automatic resizing.


### scrollSelected
_Default value: `true`_

- Scroll to first selected item when the dropdown or a menu is opened.

---

## Keyboard navigation
### keyboard
_Default value: `true`_

- Whether or not to enable keyboard navigation.
- If enabled, the following keys can be used to interact with the dropdown;

---

## Nesting
### nested
_Default value: `true`_

- Whether or not to enable multi-level nesting.
- If disabled, all items will be displayed in a single menu.


### selectParents
_Default value: `false`_

- Whether or not to add menu parents as selectable items.
- If disabled and `nested` is also disabled, parent items will be displayed as text labels.

---

## Multi-select
### multi
_Default value: `false`_

- Whether or not to enable multiple item selection. 
- If populating a dropdown from a `select` element, set to `null` to auto-detect based on the `multiple` attribute.


### minSelect
_Default value: `false`_

- Minimum number of selectable items.


### maxSelect
_Default value: `false`_

- Maximum number of selectable items.

---

## Links
### selectLinks
_Default value: `false`_

- Whether or not to make links selectable.


### followLinks
_Default value: `true`_

- Whether or not to follow link URLs.

## Close
### closeText
_Default value: `Close`_

- Text used for the close button.

### autoClose
_Default value: `true`_

- Whether or not to close automatically when the dropdown loses focus.

### autoCloseMax
_Default value: `true`_

- Whether or not to close the dropdown when the maximum number of selectable items has been reached.

### autoCloseLink
_Default value: `false`_

- Whether or not to close the dropdown when a link is clicked.

### closeReset
_Default value: `true`_

- Whether or not to reset the dropdown when it is closed.
- When resetting, all menus are reverted back to their original positions.

## Back
### backText
_Default value: `Back`_

- Text used for the back button.

---

## Toggle
### toggleText
_Default value: `Please select`_

- Default text used for the toggle button.

### autoToggle
_Default value: `true`_

- Whether or not to update the toggle button text with the selected item(s).

### autoToggleLink
_Default value: `false`_

- Whether or not to update the toggle button text when a link is selected.
- Requires `autoToggle` to be enabled.

### autoToggleHTML
_Default value: `false`_

- Replace the toggle text with HTML contents of selected item(s)
- Requires `autoToggle` to be enabled.

---

## Title
### titleText
_Default value: `Please select`_

- Default title text

### autoTitle
_Default value: `true`_

- Whether or not to update the title text with the menu title.
- The menu title is determined from the parent item.