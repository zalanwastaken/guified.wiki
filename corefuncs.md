# Core functions
This page goes over a few important core functions, that will help you get started with Guified right away.

## Element constructors
***For element structure go [here](https://github.com/zalanwastaken/guified/wiki/elements)***

#### `guified.elements.text(text, x, y)`
This function creates a simple text element, that displays the given text.

**Arguments:**
* text: string - The text to display
* x: number - The x-axis
* y: number - The y-axis

**Returns:** The element object

**Example:**
```LUA
local guified = require("<path to guified init.lua>")
local text = guified.elements.text("text", 0, 0)
```
**NOTE:** You must register the element object to see it

## The registry
#### `guified.registry.register(element, idlen)`
This function registers the given element in the argument `element`.
Registered elements are automatically drawn, updated, and receive events.

**Arguments:**
* element: element - The element to register
* idlen: number - The target id length(Makes the id *that* long), defaults to 16

**Returns:** a bool, true for success, false for failure

**Example:**
```LUA
local guified = require("<path to guified init.lua>")
local text = guified.elements.text("text", 0, 0)
print(guified.registry.register(text))
```
<hr>

#### `guified.registry.remove(element)`
This function removes the given element from the registry.

**Arguments:**
* element: element - The element to remove

**Returns:** a bool, true for success, false for failure

**Example:**
```LUA
local guified = require("<path to guified init.lua>")
local text = guified.elements.text("text", 0, 0)
guified.registry.register(text)
print(guified.registry.remove(text))
```
<hr>

#### `guified.registry.isRegistered(element)`
This function checks if the given element is registered

**Arguments:**
* element: element - The element to check

**Returns:** a bool, true if the element is registered, false if not

**Example:**
```LUA
local guified = require("<path to guified init.lua>")
local text = guified.elements.text("text", 0, 0)
guified.registry.register(text)
print(guified.registry.isRegistered(text))
guified.registry.remove(text)
print(guified.registry.isRegistered(text))
```
