As a complete rewrite, v2 has introduced some features and changes which break backward-compatibility. Please review the changes below and read the rest of the Wiki for details on integrating with the new version.

----

## Options

### Removed

The following options were removed;

- maxHeight
- maxWidth
- toggleElem
- multiple _(renamed to `multi`)_

### Added

The following options were added;

- [multi](https://github.com/daneWilliams/jquery.dropdown/wiki/Options#multi) _(previously `multiple`)_
- [collision](https://github.com/daneWilliams/jquery.dropdown/wiki/Options#collision)
- [scrollSelected](https://github.com/daneWilliams/jquery.dropdown/wiki/Options#scrollselected)
- [minSelect](https://github.com/daneWilliams/jquery.dropdown/wiki/Options#minselect)
- [maxSelect](https://github.com/daneWilliams/jquery.dropdown/wiki/Options#maxselect)
- [autoCloseMax](https://github.com/daneWilliams/jquery.dropdown/wiki/Options#autoclosemax)
- [autoCloseLink](https://github.com/daneWilliams/jquery.dropdown/wiki/Options#autocloselink)
- [closeReset](https://github.com/daneWilliams/jquery.dropdown/wiki/Options#closereset)
- [selectLinks](https://github.com/daneWilliams/jquery.dropdown/wiki/Options#selectlinks)
- [followLinks](https://github.com/daneWilliams/jquery.dropdown/wiki/Options#followlinks)
- [autoToggleLink](https://github.com/daneWilliams/jquery.dropdown/wiki/Options#autotogglelink)

### Modified

The following options were modified;

- [autoResize](https://github.com/daneWilliams/jquery.dropdown/wiki/Options#autoresize) _(default changed from `300` to `200`)_
- classes _(default icon classes removed, now added with CSS)_

---

## Callbacks

The event naming system has changed in v2. Any custom functionality using event callbacks must be updated to the new formats.

`dropdown-before-open``..........`**[`dropdown.open:before`](https://github.com/daneWilliams/jquery.dropdown/wiki/Callbacks#open-dropdown)**

`dropdown-after-open``...........`**[`dropdown.open`](https://github.com/daneWilliams/jquery.dropdown/wiki/Callbacks#open-dropdown)**

`dropdown-before-close``.........`**[`dropdown.close:before`](https://github.com/daneWilliams/jquery.dropdown/wiki/Callbacks#close-dropdown)**

`dropdown-after-close``..........`**[`dropdown.close`](https://github.com/daneWilliams/jquery.dropdown/wiki/Callbacks#close-dropdown)**

`dropdown-before-open-menu``.....`**[`dropdown.open.menu:before`](https://github.com/daneWilliams/jquery.dropdown/wiki/Callbacks#open-menu)**

`dropdown-after-open-menu``......`**[`dropdown.open.menu`](https://github.com/daneWilliams/jquery.dropdown/wiki/Callbacks#open-menu)**

`dropdown-before-close-menu``....`**[`dropdown.close.menu:before`](https://github.com/daneWilliams/jquery.dropdown/wiki/Callbacks#close-menu)**

`dropdown-after-close-menu``.....`**[`dropdown.close.menu`](https://github.com/daneWilliams/jquery.dropdown/wiki/Callbacks#close-menu)**

`dropdown-before-resize``........`**[`dropdown.resize:before`](https://github.com/daneWilliams/jquery.dropdown/wiki/Callbacks#resize)**

`dropdown-after-resize``.........`**[`dropdown.resize`](https://github.com/daneWilliams/jquery.dropdown/wiki/Callbacks#resize)**

`dropdown-before-reset``.........`**[`dropdown.reset:before`](https://github.com/daneWilliams/jquery.dropdown/wiki/Callbacks#reset)**

`dropdown-after-reset``..........`**[`dropdown.reset`](https://github.com/daneWilliams/jquery.dropdown/wiki/Callbacks#reset)**

`dropdown-before-select``........`**[`dropdown.select:before`](https://github.com/daneWilliams/jquery.dropdown/wiki/Callbacks#select)**

`dropdown-after-select``.........`**[`dropdown.select`](https://github.com/daneWilliams/jquery.dropdown/wiki/Callbacks#select)**

`dropdown-before-deselect``......`**[`dropdown.deselect:before`](https://github.com/daneWilliams/jquery.dropdown/wiki/Callbacks#deselect)**

`dropdown-after-deselect``.......`**[`dropdown.deselect`](https://github.com/daneWilliams/jquery.dropdown/wiki/Callbacks#deselect)**