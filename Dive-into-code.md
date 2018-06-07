This is an overview of Pencil2D code base.

# Projects

The whole project is organized into 3 sub-projects:

 - `app`: holding everything about the GUI, e.g, tool panel, color wheel and Timeline etc.
 - `core_lib`: the engine of Pencil2D, mostly about animation, drawing things and tool manipulations.
 - `tests`: a collection of unit tests.

You will see these 3 sub-projects in QtCreator when you open the Pencil2D project, and you can find identical folder names in the repository.

# Where to start with?

At the time of writing, there are nearly 200 source files in the Pencil2D repository. But you only have to pay attention at a few of them at the begining, these main classes formed the backbone of Pencil2D. If you know how these classes work, you will be able to pick up Pencil2D code base very quickly.

Let's start with the `app/main.cpp`, the entry point of Pencil2D (and most of the other C++ programs as well). There is a lot of command line parameter handling code, just skip through them at the moment. What you need to know is it constructs the MainWindow2 at line 215 `MainWindow2 mainWindow;`

The **MainWindow2**, as the name said, is the main window of Pencil2D. The whole application starts here. Go to `MainWindow2`'s constructor, you will find the Pencil2D's initialization process. It initialized the most important classes in Pencil2D, including `Object`, `Editor`, and `ScribbleArea`.

## MainWindow

MainWindow holds all the subpanels. Please see the following image for the names of every subpanel and their corresponding C++ class name. And you can find the process of creating subpanels in `MainWindow2::createDockWidgets()`.

![Imgur](https://i.imgur.com/ck4aIpA.png)

MainWindow handles menu actions. For example, if you want to know what Pencil2D does when a user clicks **New Bitmap Layer** from **Layer** menu, you can find the answer in `MainWindow2::createMenus()`.

MainWindow handles file save/load as well. Take a look at those functions for further details
- `MainWindow2::newDocument()`
- `MainWindow2::openDocument()` 
- `MainWindow2::saveDocument()`
- `MainWindow2::saveAsNewDocument()`

## Editor

One of the most important member object in Pencil2D.

## Object

## ScribbleArea







