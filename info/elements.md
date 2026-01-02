# Elements

Elements are the building blocks of UI in Guified.

Everything you see on screen in Guified — text, buttons, grids, inputs — is an element.

**They are objects with behavior, not just things you draw.**

### What Is an Element?

At its core, an element is a Lua table that may contain:

* a draw function
* an optional update function
* optional input handlers
* internal metadata
* functions to change variable data or state
#### Example:
The following line will create a element
```LUA
local element = guified.elements.text("Hello World !", 0, 0)
```
Conceptually the element will look like:
```LUA
element = {
    _guified = {
        draw = function() end
    },
    setText = function() end,
    setPOS = function() end,
    getPOS = function() end
}
```
###### Note: The above only shows what the output of the function will have the code inside the actual structure `draw`,`setText`,`getPOS`,`setPOS` functions is not shown

### The element structure
Elements can have many functions to handle events. The full structure is as shown below.

```LUA
local element = {
    _guified = {
        -- all functions that are called by guified or visible to guified must be located in the _guified table inside the root element table
        name = "string", -- the element name, this is required in all elements
        draw = function()
            -- required in all elements
            -- may contain draw code
        end,
        update = function(dt)
            -- optional
            -- may contain update code
        end,
        keypressed = function(key)
            -- optional
            -- may contain code to execute when a keypress happens
            -- the argument key will have what key was pressed
        end,
        textinput = function(key)
            -- optional
            -- may contain code to execute when a keypress happens
            -- the argument key will contain what key was pressed
            -- this function only executes when a text key is pressed for ex. the key A
            -- this function also handles caps and shifting automatically
        end,
        mousemoved = function(x, y, dx, dy, istouch)
            -- optional
            -- may contain code to execute when the mouse is moved
            -- x and y contain the x and y axis of the mouse
            -- dx and dy contains the displacement of the x and y axis from last resting position
            -- istouch contans a bool telling if the mouse movement was doing via touch(touchscreens, or mobile)
        end,
        movepressed = function(x, y, btn, istouch, presses)
            -- optional
            -- may contain code to execute when the mouse is moved
            -- x and y contain the x and y axis of the mouse
            -- btn contains which button was pressed 1 for primary(left) and 2 for secondary(right)
            -- istouch contans a bool telling if the mouse movement was doing via touch(touchscreens, or mobile)
            -- presses contains how many mouse presses happened in a short ammount of time
        end,
        resize = function(w, h)
            -- optional
            -- may contain code to execute when the window is resized
            -- w contains the new window width and h contains the new window height
        end,
        onregister = function()
            -- optional
            -- may contain code to execute when the element is registered to the registry
        end,
        onremove = function()
            --optional
            -- may contain code to execute when the element is removed from the registry
        end
    }
}
```

# Element constructors
Guified uses element constructors to build the element table structures.

Element constructors are a simple and good way to not hardcode elements and make them very versatile.

Element constructors are functions that recieve a few args and spit out a element.

Guified has the following functions element constructors:
```LUA
---@param text string
---@param x number
---@param y number
---@param w? number Optional
---@param h? number Optional
---@param fgclr? Color Optional
---@param bgclr? Color Optional
---@param hoverclr? Color Optional
---@param activebtn? number Optional
---@return element
guified.elements.button(text, x, y, w, h, bgclr, fgclr, hoverclr, activebtn)

---@param text string
---@param x? number Optional
---@param y? number Optional
---@return element
guified.elements.text(text, x, y)

---@param text string
---@param x? number Optional
---@param y? number Optional
---@param align? string Optional
---@param maxalign? number Optional
---@return element
guified.elements.textf(text, x, y, align, maxalign)

 ---@param x number
---@param y number
---@param image string|image image or the path to the image file
---@return element
guified.elements.image(x, y, image)

---@param x number
---@param y number
---@param w number
---@param h number
---@param mode? string optional fill or line
---@param bgclr? Color optional
---@param fgclr? Color optional
---@param placeholderTXT? Color optional
---@param activebtn? number optional. 1 = left, btn 2 = right btn
---@param activebydefault? boolean optional is the element active(selected) by default ?
---@param limit? number optional limit of the enterable text
---@return element
guified.elements.textInput(x, y, w, h, mode, bgclr, fgclr, hoverclr, placeholderTXT, activebtn, activebydefault, limit)--good luck remembering the args for this one

---@param x number
---@param y number
---@param w? number Optional
---@param h? number Optional
---@param mode? string Optional
---@param clr? Color Optional
---@return element
guified.elements.box(x, y, w, h, mode, clr)

---@return element
guified.elements.guifiedSplash()

---@param x number
---@param y number
---@param defaultstate? boolean Optional
guified.elements.toggleButton(x, y, defaultstate)
```
Details about the constructore functions [here](https://github.com/zalanwastaken/guified/wiki/constructor_funcs)
