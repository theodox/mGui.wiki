# Installation

Installation is simple: just make sure that the mGui folder (the one containing \_\_init\_\_.py) is on your path.

# Importing

The most common use case is to import everything in mGui.gui.  Depending on your personal style you can write

    from mGui.gui import *
    with Window('root') as w:
        with ColumnLayout('col'):
             Text('txt', label = 'Example')
    w.show()

or 
    import mGui.gui as gui
    with gui.Window('root') as w:
        with gui.ColumnLayout('form'):
             gui.Text('txt', label = 'Example')
    w.show()

These are interchangeable

# Similarities to maya.cmds

All of the base mGui classes correspond to commands and widgets in maya.cmds. The only difference in naming is that the mGui versions (being classes) as capitalized.  Thus:

    cmds.button       =   Button 
    cmds.menu         =   Menu
    cmds.columnLayout =   ColumnLayout

and so on.  All of the flags from the maya.cmds version are supported as well.  The version here on github uses only the long names of the flags (ie,  `Button('b', width=100)` rather than `Button('b', w=100)`.

If you'd rather use short flag names, you can regenerate your local copy of *mGui.core.controls* and *mGui.core.layouts* using the functions `generate_controls` and `generate_layouts` functions in *mGui.helpers*. More discussion [here](http://techartsurvival.blogspot.com/2014/03/maya-gui-ii-all-your-base-classes-are.html)
    
# New things to learn
There are two key differences in usage. 

## All controls have an explicit name
In cmds, many controls don't have to be named explicitly. Some, like `cmds.button`, try to name themselves after the label you pass in; others (such as `cmds.textField`) are rarely named at all. 

in mGui, every control should get an explicit name. While this seems like extra typing, it's how the mGui controls handle dotted access.  So in an mGui layout like this:

    with ColumnLayout('root') as root:
         Button('button1', label = 'press me')  
         with RowLayout('bottom', numberOfChildren=2):
              Button('cancel', label = 'cancel')
              Button('go', label = 'activate')

You could access the `go` button as `root.bottom.go`.  So the typing you spend on naming controls you get back by not having to create and manage variables for retrieving your controls later.

For some controls, such as separators or passive labels, you may not want to bother creating names. If you pass 'None' as a name the control won't be accessible with dot notation but it will work normally otherwise.

## mGui objects are classes, not commands

This is mostly a semantic issue, but `mGui.gui.Button` is a class while `cmds.button` is a function.  Since the gui widgets get created when the class is instantiated the written code will be almost the same.  The real benefits of the class come when you need to do more complex setup, since you can get and set class properties far easily than you can query or edit command objects:

       b = Button('go')
       b.label = 'some very long string'
       b.width = len(b.label) * 10
       b.backgroundColor = (1,1,0)

## layout contexts

mGui layout objects are python context managers, which means they support the `with` statement.  This allows you to see the scope of your layouts clearly:

     with Window('w', title = 'example') as w:
          with ColumnLayout('main'):
               Text(None, label = 'Header text', align = 'center')
               with ScrollLayout('scroll'):
                    with ColumnLayout('subscroll')
                         Button('inner1', label  = 'inside a scroll layout')
                         Button('inner2', label  = 'inside a scroll layout')
                         Button('inner3', label  = 'inside a scroll layout')
                with RowLayout('bottom', numberOfChildren=2):
                   Button('cancel', label = 'cancel')
                   Button('go', label = 'activate')

In this example the window has 3 immediate children - a `Text`, a `ScrollLayout` and a `RowLayout`.  The `ScrollLayout` and the `RowLayout` have their own children. The context manager makes it obvious who belongs to whom.