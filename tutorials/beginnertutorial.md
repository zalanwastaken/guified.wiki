# Tutorial: Beginner project tutorial
In this tutorial we will be creating a simple hello world using Guified

### **What you need**
- Basic knowledge of LOVE2D and Lua
- Basic knowledge of BASH and using a computer through commands
- A will to learn

### Before we start:-
Install the dependencies.<br>
FOR APT
```bash
sudo apt install love wget unzip -y # the y flag here says yes to everything
```
FOR PACMAN
```bash
sudo pacman -S love wget unzip
```

### Lets start:-

### Step 1
Download Guified
```bash
wget https://github.com/zalanwastaken/guified/releases/download/B-1.0.0/B-1.0.0.zip
```

### Step 2
Setup your project folder

```bash
mkdir project
cd project
touch main.lua
touch conf.lua
mkdir libs
```

It should look something like this
```
project
|-main.lua
|-conf.lua
|-libs/
```

### Step 3
Move Guified into your project folder

```bash
cd ..
unzip B-1.0.0.zip
mv B-1.0.0 ./project/libs/guified
```

now your project should look like this
```
project
|-main.lua
|-conf.lua
|-libs/
| |-guified/
```
NOTE: the stuff inside the guified folder is not shown here

### Step 4
Now we will start by writing some code<br>
Use your text editor of choice
```lua
local guified = require("libs.guified") -- the guified API
--                                              x  y   text
local text = guified.registry.elements.text:new(0, 0, "Hello world") -- We will create the text object to register
guified.registry.register(text) -- now we will register the object. if we dont register the object it will not be shown
```

Now if you run your program using the following command you should see "Hello world" written on the love2d screen
```bash
love .
```

### Done !
