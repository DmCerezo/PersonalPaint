# Basic Paint Application

A simple Java-based drawing application built using Swing components and the `Graphics2D` API. This project allows users to draw basic geometric shapes, select colors, and toggle between filled and outlined figures.

## 🚀 Features

* **Drawing Tools:** Support for drawing lines, rectangles, and ellipses.
* **Tool Selection:** A top toolbar containing two-state buttons for each shape, keeping the active shape selected.
* **Status Bar:** A bottom status bar that indicates the currently active shape.
* **Color Palette:** Predefined color selection located at the bottom of the interface.
* **Fill Option:** A checkbox to toggle between drawing filled shapes or just their outlines.
* **Single-Shape Canvas:** The central canvas only displays the most recently drawn shape, without storing a vector of shapes.
* **File Menu:** A menu with a "File" option containing "New", "Open", and "Save". 
    * *Note:* "Open" and "Save" launch a `JFileChooser` dialog but do not actually save or load files. The "New" option has no functionality in this version.

## 🛠️ Technical Details

* **Custom Canvas (`Lienzo`):** The main drawing area is a custom class named `Lienzo` that inherits from `JPanel`. 
* **Encapsulation:** The canvas manages its properties (active shape, color, and fill) using setter and getter methods.
* **Graphics2D & Shapes:** Rendering uses the overridden `paint(Graphics)` method, `Graphics2D`, and `Shape` objects like `Line2D.Float`, `Rectangle2D.Float`, and `Ellipse2D.Float`
