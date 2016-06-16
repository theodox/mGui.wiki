In conventional Maya GUI, widgets provide one or more callbacks: a button, for example, provides a 'command' callback which will invoke a function or other callable object when the button is pressed:

    def test_function(*_):
        print "pressed"

    b = cmds.button('example', command=test_function)

This works, but it's often troublesome to manage: it encourages you to interleave your functional code and your gui layout, since it's awkward to assign the callback functions after the gui has been declared. More importantly it forces you to create a complex function if a UI action has to trigger multiple behaviors: for example, clicking a button might do something to the scene, highlight an item elsewhere in the UI, and update the title of the currently open window -- but you'll have to shoehorn these three, quite distinct jobs into a single callback function.

# Events

To make it easier to work with callbacks, mGui uses an [event based](http://theodox.github.io/2014/main_event) paradigm: each callback provided by Maya is a callable object.  You can add functions to the object using the `+=` operator.  This is the mGui equivalent to the button example above:

    def test(*a, **kw):
        print "pressed"

    b = Button()
    b.command += test

Since b's `command` is an [Event](https://github.com/theodox/mGui/blob/master/mGui/events.py) object you can add more functions using the same syntax.  This will add a second function to the above button:

    def add_cube(*_, **kw):
        cmds.polyCube()

    b.command += add_cube

Now pressing the button will both print the message and also create a polyCube in the scene. You can remove functions the same way:
    
    b.command -= test   # removes the printout, but the polyCube will still be created

This makes it easier to keep different aspects of your tool (GUI updates, scene operations and so on) separated out cleanly.

## 'Sender'

You probably noticed that the test function included two extra arguments. The first (`*a` in the example) passes along any arguments from the Maya gui widget, since some Maya widgets provide arguments when manipulated.  The keyword argument is added by mGui automatically.  It adds an _extremely_ useful function to all callbacks: it remembers which widget fired the event and passes it to the callback function as the keyword argument 'sender':

     def who_sent_me(*_, *kw):
         print kw['sender'], "was clicked"

     b.command += who_sent_me

will print something like `|window23|columnLayout5|button123 was clicked'. Combined with the fact that every mGui widget includes a `tag` field for storing data it becomes very easy to react to specific combinations of gui and data without a lot of work to match them up.  Here's a really simple example that will select scene objects from a window:

     def select_clicked(*_, **kw):
         cmds.select(kw['sender'].tag)

     with Window() as w: 
         with ColumnLayout() as c:
              for item in cmds.ls(type='transform')[:10]:
                  b = Button(label = "select " + item, tag=item)
                  b.command += select_clicked
       
     w.show()

In more conventional Maya programming you'd need to create a separate callable object or function for each item in the scene, or try to pack the information into some kind of dictionary to retrieve it later.  `sender` and `tag` make this kind of task much simpler.




                  