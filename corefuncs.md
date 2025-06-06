## GUI Elements 🖼️

### guified.elements.button(text, x, y, w, h, bgclr, fgclr, activebtn) 🔘

Creates a new button element.

- **Parameters**:
  - `text`: Text to display on the button
  - `x`, `y`: Position of the button
  - `w`, `h`: Width and height of the button
  - `bgclr`, `fgclr`: Background and foreground color
  - `activebtn`: Which mouse button clicks the button
    - 1 = Primary
    - 2 = Secondary
- **Return**: button element

### guified.elements.text(text, x, y) 🗒

Creates a new text element.

- **Parameters**:
  - `text`: Text to display
  - `argx`, `argy`: Position of the text
- **Return**: text element

### guified.elements.textf(text, x, y, maxalign, align) 🗒

Creates a new text element.

- **Parameters**:
  - `text`: Text to display
  - `argx`, `argy`: Position of the text
  - `maxalign`: maximum align value
  - `align`: center, left or right
- **Return**: textf element


### guified.elements.box(x, y, w, h, mode, clr) 📦

Creates a new box element.

- **Parameters**:
  - `x`, `y`: Position of the box
  - `w`, `h`: Width and height of the box
  - `mode`: Drawing mode ("fill" or "line")
  - `clr`: Color of the box (optional, defaults to white)
- **Return**: box element

### guified.elements.image(x, y, image) 🖼️

Creates a new image element.

- **Parameters**:
  - `x`, `y`: Position of the image
  - `image`: LÖVE image object to display
- **Return**: image element

### guified.elements.guifiedsplash() 🖼️

Creates a new image element.

- **Return**: guifiedsplash element

### guified.elements.textinput(x, y, w, h, mode, bgclr, fgclr, placeholderTXT, activebtn, activebydefault, limit) 🗒

Creates a new textinput element.

- **Parameters**:
  - `x`, `y`: Position of the element
  - `w`, `h`: Dimensions of the element
  - `mode`: Fill or line
  - `bgclr`, `fgclr`: Background and foreground color
  - `placeholderTXT` : The placeholder text (optional)
  - `activebtn`: Which mouse button clicks the button
    - 1 = Primary
    - 2 = Secondary
  - `activebydefault` : Is the element active by default (optional)
  - `limit`: Max enterable text
- **Return**: textinput element


## Registry Management 📋

### guified.registry.register(element, id\_length) ➕

Registers a GUI element for drawing and updating.

- **Parameters**:
  - `element`: The element to register
  - `id_length`: Length of the generated ID (optional)
- **Return**: ID of the registered element

### guified.registry.remove(element) ➖

Removes a registered GUI element.

- **Parameters**:
  - `element`: The element to remove (or its ID as a string)

## Window Management 🫐

### guified.funcs.setWindowToBeOnTop() 📌

Sets the window to always be on top of other windows.

## Draw and Update Control 🎨

### guified.registry.setDraw(bool) 🔄

Toggles the drawing of GUI elements on/off.

### guified.registry.setUpdate(bool) 🔄

Toggles the updating of GUI elements on/off.

### guified.registry.toggleDraw() 🔄
#### DEPRICATED
Toggles the drawing of GUI elements on/off.

### guified.registry.toggleUpdate() 🔄
#### DEPRICATED
Toggles the updating of GUI elements on/off.

### guified.getDrawStatus() 🟢

Returns the current draw status.

- **Return**: boolean

### guified.getUpdateStatus() 🟢

Returns the current update status.

- **Return**: boolean

### guified.funcs.updateFont(font, size) 🔤
Updates the font
- **Parameters**:
  - `font`: Font or path to the font file
  - `size`: Font size

### guified.funcs.getFontSize() 🔤
#### DEPRICATED
Returns the current font size used for text rendering.

- **Return**: number

### guified.funcs.setFontSize(size) 🔤
#### DEPRICATED
Sets the font size for text rendering.

- **Parameters**:
  - `size`: The new font size to set

## Utility Functions 🛠️

### guified.funcs.getIdTable() 🆔

Returns the table containing all registered element IDs.

- **Return**: table of element IDs

### guified.registry.isRegistered(element) 🔤
Returns if the element is registered or not
- **Parameters**:
  - `element`: Element to check

- **Return**: boolean


## External Call Handlers 🔌

### guified.extcalls.drawf() 🎨

Handles the `love.draw` event.
Calls the internal draw handler with the current drawstack.

### guified.extcalls.updatef() ⏱️

Handles the `love.update` event.
Calls the internal update handler using `love.timer.getAverageDelta()`.

### guified.extcalls.textinputf(key) ⌨️

Handles the `love.textinput` event.
Passes `key` to the internal text input handler.

* **Parameters**:
  * `key`: `string` — character input from LÖVE

### guified.extcalls.keypressedf(key) ⌨️

Handles the `love.keypressed` event.
Passes `key` to the internal keypress handler.

* **Parameters**:
  * `key`: `string` — key from LÖVE’s keypressed callback

### guified.extcalls.resizef(w, h) 🖥️

Handles the `love.resize` event.
Passes new dimensions to the internal resize handler.

* **Parameters**:
  * `w`, `h`: `number` — new width and height

### guified.extcalls.getDrawStack() 🧱

Returns the internal drawstack table.

* **Return**: `table` of drawable elements

### guified.extcalls.getUpdateStack() 🔄

Returns the internal updatestack table.

* **Return**: `table` of updateable elements

### guified.extcalls.getTextInputStack() ⌨️

Returns the internal textinput handler stack.

* **Return**: `table` of textinput handlers

### guified.extcalls.getKeypressedStack() ⌨️

Returns the internal keypressed handler stack.

* **Return**: `table` of keypressed handlers

### guified.extcalls.quit() 👋

Handles cleanup when the app quits.

## Variables

### `guified`.**__VER__** 🏷️
String containing the current version of the Guified library.

### `guified`.**__INTVER__** 🏷️
String containing the current version of the Guified library.

### `__GUIFIEDGLOBAL__`.rootfolder
Path to the guified root folder.
Used by modules to invoke guified init.

### `__GUIFIEDGLOBAL__`.font
Font used by guified

### `__GUIFIEDGLOBAL__`.fontsize
Size of the font used by guified

