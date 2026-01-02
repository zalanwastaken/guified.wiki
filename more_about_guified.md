# Framework and Library?

**Yes**. And that’s not a joke.

### Framework-style
```LUA
guified.registry.register(
    guified.elements.text("Hello", 0, 0)
)
```
#### Guified:

* manages draw
* manages update
* handles input

You just describe what exists.

### Library-style
```LUA
local mytext = guified.elements.text("Hallo", 0, 0)

function love.draw()
    mytext._guified.draw()
end
```
#### You:

* own the loop
* control when things render
* mix with raw LÖVE freely
* *Guified stays out of your way.*

# Core Philosophy

### Guified is built on a few strong (and slightly unhinged) beliefs:

* Boilerplate is the enemy
* Performance matters more than elegance
* Opt-in complexity beats forced simplicity
* Power to the dev
* More in less

