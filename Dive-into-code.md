This is an overview of Pencil2D code base.

# Projects

The pencil2d project is organized into 3 sub-projects:

 - `app`: holding everything related to GUI, e.g, tool panel, color wheel and Timeline etc.
 - `core_lib`: the engine of Pencil2D, mostly about animation, drawing and tool manipulations.
 - `tests`: a collection of unit tests.

You can see these 3 subprojects in QtCreator when you open the Pencil2D project and find identical folder names in the repository.

# Where to start with?

At the time of writing, there are nearly 200 source files in the Pencil2D repository. But you really only need to focus on a few of them, the most important classes which formed the backbone of Pencil2D. They are `MainWindow2`, `Editor`, `Object` and `ScribbleArea`. Once you get the idea of how these classes work, you will be able to pick up Pencil2D code base very quickly.

## The entry point

Let's start with the `app/main.cpp`, the entry point of Pencil2D (and most of other C++ programs as well). Ignore most of the command-line handling code at the moment and find the line `MainWindow2 mainWindow;` (it's at line 220 at the time of writing).

**MainWindow2**, as the name said, is the main window of Pencil2D. The whole application starts here. Go to the constructor of MainWindow2 in `mainwindow2.cpp`, you will find the Pencil2D's initialization process there. In the constructor, it creates an `Object` (it's an animation project actually), `Editor` (the central part of the animation engine), `ScribbleArea` (where you draw things) and all dock panels one by one.

## MainWindow

MainWindow itself doesn't do much work, but it holds all the subpanels and menus. It's great to start tracing code by picking a menu action, for example, Open a Project.

If you go to `MainWindow2::createMenus()`, you will see all the menu actions connecting here. 
```cpp
connect(ui->actionOpen, &QAction::triggered, this, &MainWindow2::openDocument);
```
The line of code above tells you that `MainWindow2::openDocument()` will be called when a user clicks "Open" from the File menu. From the function you get a good start point to find out what pencil2d does for opening a file.

MainWindow holds all the subpanels as well. Please find the process of creating subpanels in `MainWindow2::createDockWidgets()`. All the subpanel should have a straight forward C++ class name like `Timeline` and `ToolBox`. Simply go to the corresponding cpp file for further details.

![Imgur](https://i.imgur.com/ck4aIpA.png)

## Object

**Object** is where your animation assets are stored in. Go to `object.h`, you will find that the `Object` structure holds a list of Layers (`QList<Layer*> mLayers;`). And a layer holds multiple KeyFrames. Opening a project is the process of converting a pclx file into a `Object` structure. Similarly, saving a project is a process of converting the Object structure back into a pclx file.

Currently, there are 4 types of Layer: Bitmpa, Vector, Sound and Camera layer. Also 4 types of KeyFrames: BitmapImage, VectorImage, Soundclip and Camera. When a user add a new bitmap key, it literally creates a BitmapImage, and then insert it into a Bitmap Layer.

## Editor

## ScribbleArea







