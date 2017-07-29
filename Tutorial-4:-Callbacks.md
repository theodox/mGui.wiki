> This tutorial assumes you've worked your way through the previous tutorials

# Maya Callbacks

Vanilla maya widgets trigger actions through the use of callbacks - functions that are assigned to pre-defined events such as a button push, the selection of a line in a treeview, or the resizing of a window. 

1. **Scope**  When you assign the callback maya will need access to the function you want to call.  That often creates tight coupling between the gui layout and the function you want to call. Moreover, managing these callbacks in maya can be a [tricky subject](https://theodox.github.io/2014/maya_callbacks_cheat_sheet).
2. **Parameters**  It's very common to have many gui items which do the same job, but which work on slightly different data: for example, buttons to create small, medium and large object are almost identical except for some information about the size of the object.
3. **Purpose**.  Gui work often involves a mix of behaviors that are quite distinct.  Pressing a button might move something in your maya scene, expose a new set of controls in your window, and enable some buttons.  

mGui tries to address all three of these problems with its [[event mechanism||Events and callbacks]].  Events try to address all three of the main weaknesses in conventional Maya gui programming; we'll point out how as we go along.

## example 1: the basics

Lets start with the classic button handler.  

    from mGui.gui import *
    from mGui.forms import *

    def handler(*args, **kwargs):
        print "I was pressed"

    with Window() as w:
         with FillForm() as f:
             b = Button("press me")
             b.command += handler
    w.show()

this will create a window with a single button, that when pressed prints out a message.  The important line is:

    b.command += handler

which means "add the handler to the buttons command event"
