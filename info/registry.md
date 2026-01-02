# The Registry
At the heart of Guified is the registry.

### Instead of manually calling draw() and update() on everything, you:

* register elements

* unregister them

* optionally attach polling callbacks

### This lets Guified:

* handle drawing
* handle updates
* handle events

### How does it work?
**You register an [element]() with the guified registry** and guified handles drawing, updating and passing events to the element.

