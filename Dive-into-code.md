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

Please see the following image for the names of every subpanel and their corresponding C++ class name. And you can find the process of creating subpanels in `MainWindow2::createDockWidgets()`.

![Imgur](https://i.imgur.com/ck4aIpA.png)

MainWindow handles menu actions. For example, if you want to know what Pencil2D does when a user clicks **New Bitmap Layer** from **Layer** menu, you can find the answer in `MainWindow2::createMenus()`.

## Editor

## Object

## ScribbleArea







