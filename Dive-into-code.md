This is an overview of Pencil2D code base.

# Projects

The pencil2d project is organized into 3 sub-projects:

 - `app`: holding everything related to GUI, e.g, tool panel, colour wheel and Timeline etc.
 - `core_lib`: the engine of Pencil2D, mostly about animation, drawing and tool manipulations.
 - `tests`: a collection of unit tests.

You can see these 3 subprojects in QtCreator when you open the Pencil2D project and find identical folder names in the repository.

# Where to start with?

At the time of writing, there are nearly 200 source files in the Pencil2D repository. But you really only need to focus on a few of them, the most important classes which formed the backbone of Pencil2D. They are `MainWindow2`, `Editor`, `Object` and `ScribbleArea`. Once you get the idea of how these classes work, you will be able to pick up Pencil2D code base very quickly.

## The entry point

Let's start with the `app/main.cpp`, the entry point of Pencil2D (and most of the other C++ programs as well). Ignore most of the command-line handling code at the moment and find the line `MainWindow2 mainWindow;` (it's at line 220 at the time of writing). The whole application starts here.

## MainWindow

**MainWindow2**, as the name said, is the window you will see when launching Pencil2D. Go to MainWindow2's constructor in `mainwindow2.cpp`, you will find the initialization process of Pencil2D there. In the constructor, it creates an `Object` (it's an animation project actually), `Editor` (the central part of the animation engine), `ScribbleArea` (where you draw things) and all subpanels including tools, colour wheel, timeline and so on.

MainWindow acts as a bridge between the GUI widgets and the core engine.

### Menus

Usually, it's good to start understanding the code with a menu action, for example: Open a Project.

Firstly, go to `MainWindow2::createMenus()`, where all the menu actions are connected. And find the following line.
```cpp
connect(ui->actionOpen, &QAction::triggered, this, &MainWindow2::openDocument);
```
This line of code tells you one thing: when a user hits **Open** from the File menu, it will call  `MainWindow2::openDocument()`. 

Reference: [Qt signal & slot](http://doc.qt.io/qt-5/signalsandslots.html)

So you will be able to find out what actually happens when opening a file by checking the function `MainWindow2::openDocument()`. (Tip: jump to the function by Ctrl + clicking the function name in QtCreator)

Similarly, you can check all other menu actions.

### Subpanels

MainWindow holds all the subpanels as well. `MainWindow2::createDockWidgets()` is the place of creating and initialising subpanels. All the subpanels should have a straight forward C++ class name like `Timeline` or `ToolBox`. Simply go to the corresponding cpp file for further details.

![Imgur](https://i.imgur.com/ck4aIpA.png)

## Object

**Object** is where your animation assets are stored in. Go to `object.h`, you will find that the `Object` structure holds a list of Layers (`QList<Layer*> mLayers;`). And a layer holds multiple KeyFrames. Opening a project is the process of converting a pclx file into a `Object` structure. Similarly, saving a project is a process of converting the Object structure back into a pclx file.

Currently, there are 4 types of Layer: Bitmap, Vector, Sound and Camera layer. Also 4 types of KeyFrames: BitmapImage, VectorImage, Soundclip and Camera. When a user adds a new bitmap key, it literally creates a BitmapImage, and then insert it into a Bitmap Layer.

## ActionCommands
Every method in action commands is bound to an action in the menu/top bar. Use this method to trigger a behaviour or widget. As long the behaviour is directly bound to the action, it should be implemented here.   

**Example1**: You implement a new widget and bind the action to ActionCommands::foo()

Foo opens a widget that does x instantly. This is fine.
Another outcome: Foo adds a new keyframe, this is also fine.

**Example2**: You implement a new widget and bind the action to ActionsCommands::foo(), You trigger some behaviour via a button or other UI related command, now foo() calls ActionCommands::bah().

This is wrong since bah() is not directly triggered by a command. bah() should instead be implement somewhere else where appropriate. 

## Editor
The class that keeps the bridge between the UI/Widget related code and the core engine, as well as where all managers are handled.

As of writing this the editor holds a property for
+ ColorManager
+ ToolManager
+ LayerManager
+ PlaybackManager
+ Viewmanager
+ PreferenceManager
+ SoundManager

## Manager classes
All manager classes are required to derive from BaseManager, a class which contains two core members and some virtual methods.
+ Editor
+ Object

The manager classes are to be independent of each other and should be treated as such. Their objective is to decouple logic from Editor and make it easier to organise and write tests.

## ScribbleArea
The ScribbleArea is currently a collection point where preparations are made before content is being applied to the canvas. All widgets that interacts with the canvas in one with or another, goes through this class.

Some things that are handled here:
- Event management (ie. mouse and tablet events)
- Selection related modifications and transformations
- Canvas cursor drawing
- Bitmap buffer painting
- Stroke dab making ie. all "drawFoo related methods"

## Timeline
This class is only interesting if you wish to make changes to the top row, ie. the buttons or anything related to the widget itself. This class is not where you make modifications to the cells.
![image](https://user-images.githubusercontent.com/1045397/51429110-a336b400-1c0b-11e9-9bcc-ad33d0ff2689.png)

Assuming you wanted to improve the cell UI/UX experience, then TimelineCells is much more interesting, since this is where all of that (see below) is drawn
![image](https://user-images.githubusercontent.com/1045397/51429139-e7c24f80-1c0b-11e9-9b18-39495ef2afea.png)