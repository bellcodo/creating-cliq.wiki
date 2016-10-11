# Creating Cliq
> As a formal objective, we want the students to desire working on their programs from dojo outside of class. To encourage that mentality dojo sessions need to hook the students by the content/theme, but also give them the tools to enhance the program. In this session we are going to blaze through the basics of CodeSkulptors gui packages in order to invent a character named Cliq. Cliq is a circle that will be animated to move around the screen over the course of a couple of dojos.

## Introducing Cliq
### Cleaning up the template file
> All codeskulptors start with the same example code

```python
# CodeSkulptor runs Python programs in your browser.
# Click the upper left button to run this simple demo.

# CodeSkulptor runs in Chrome 18+, Firefox 11+, and Safari 6+.
# Some features may work in other browsers, but do not expect
# full functionality.  It does NOT run in Internet Explorer.

import simplegui

message = "Welcome!"

# Handler for mouse click
def click():
    global message
    message = "Good job!"

# Handler to draw on canvas
def draw(canvas):
    canvas.draw_text(message, [50,112], 48, "Red")

# Create a frame and assign callbacks to event handlers
frame = simplegui.create_frame("Home", 300, 200)
frame.add_button("Click me", click)
frame.set_draw_handler(draw)

# Start the frame animation
frame.start()
```

* Remove all of the pieces about the message and clicking the button.
* Note that you have to add `pass` to the body of the draw function.
* Also, lets expand the window to `(500,500)`

```python
import simplegui

def draw(canvas):
    pass

# Create a frame and assign callbacks to event handlers
frame = simplegui.create_frame("Home", 500, 500)
frame.set_draw_handler(draw)

# Start the frame animation
frame.start()
```

* Get the students into the good habit of running the code after any modifications in order to catch syntax or logic errors early.

### The first objects: Cliq and Circle
> The first step in building cliq is adding a new object. At this point we are going to teach by example and just write the Cliq object. 

```python
class Cliq:
    def __init__(self):
        pass

cliq = Cliq()
```

> Its important to briefly explain what this code is doing using an analogy. I've had good success with cookie cutters and gingerbread man. The class definition is like a metal cookie cutter. When you *instantiate* a new instance of cliq its similar to cutting out a gingerbread man that a child could add icing to. so...

* `class Cliq:` is similar to metal cookie cutter
* `Cliq()` is similar to the action of cutting out a new gingerbread man
* `cliq` is similar to the actual gingerbread man cookie you could ice
* **Don't forget** to run it again and make sure the object stub is working.

> Cliq needs to be able to draw herself. As promised she will be a circle and so our first *attribute* will be a circle object. Its a good idea to pause here and let the students come up with the properties of a circle.

```python
class Circle:
    def __init__(self):
        self.center_point = (100,100)
        self.radius = 10

class ShapeAttribute:
    pass

class Cliq:
    def __init__(self):
        self.circle_shape = Circle()
        self.shape_attributes = ShapeAttribute()

cliq = Cliq()
```

* **And run it!**

### Reading the **docs**
> Reading documentation can be quite arduous. One of the challenges is getting oriented to the format and layout of the documentation. After practicing getting to the docs and reading parts for important information the act of looking things up should become easier.

* Open a new codeskupltor.
* Click on the **docs** link on the top right.
* Find the **Graphics Modules** tab on the top and select it.
* Drop down the **SimpleGUI Module - Canvas**
* In this menu you'll find another drop down for **Draw Circle on Canvas**
* The first line in the details box is showing the syntax of drawing a circle

Syntax: `canvas.draw_circle(center_point, radius, line_width, line_color)`

### Updating shape attributes
> The doc syntax shows the necessary parameters to draw a circle. The `center_point` and `radius` are intuitive, but `line_width` and `line_color` would only be knowable from the docs. Now that we know what shape_attributes to add to the ShapeAttribute class we can update it and prepare the draw function.

```python
class Circle:
    def __init__(self):
        self.center_point = (100,100)
        self.radius = 10

class ShapeAttribute:
    def __init__(self):
        self.line_width = 5
        self.line_color = "Blue"
        self.fill_color = "Green"

class Cliq:
    def __init__(self):
        self.circle_shape = Circle()
        self.shape_attributes = ShapeAttribute()

cliq = Cliq()
```

* **And run it!**

### Giving Cliq Draw Power!
> Objects are not useful if they just contain buckets of properties. What gives OO power is adding behavior. We now want to give Cliq the power to draw herself into existence on the screen.

* Create a new method on Cliq called `draw_me` which takes the canvas param.
* Have draw me call the canvas.draw_circle function.
* It looks better to make cliq `radius = 20` and `fill_color = "Yellow"`.

```python
import simplegui

class Circle:
    def __init__(self):
        self.center_point = (100,100)
        self.radius = 20

class ShapeAttribute:
    def __init__(self):
        self.line_width = 5
        self.line_color = "Blue"
        self.fill_color = "Yellow"

class Cliq:
    def __init__(self):
        self.circle_shape = Circle()
        self.shape_attributes = ShapeAttribute()
        
    def draw_me(self, canvas):
        canvas.draw_circle(
            self.circle_shape.center_point,
            self.circle_shape.radius,
            self.shape_attributes.line_width,
            self.shape_attributes.line_color,
            self.shape_attributes.fill_color
        )

cliq = Cliq()

def draw(canvas):
    cliq.draw_me(canvas)

# Create a frame and assign callbacks to event handlers
frame = simplegui.create_frame("Home", 500, 500)
frame.set_draw_handler(draw)

# Start the frame animation
frame.start()
```

# Part 2 - making her move
1. Move the frame variable to the top
2. Checked the docs for keydown handler
3. added a keymap and printed keys as pressed
4. registered a move handler in character
5. update move to include action on right
6. wrote update_x on circle
7. updated case in move to include move left
8. updated case and circle to inlcude update_y


