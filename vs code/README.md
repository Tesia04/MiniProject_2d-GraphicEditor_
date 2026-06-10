# 2D Graphics Editor in C

## Project Description

This project is a menu-driven 2D Graphics Editor implemented in C/C++. It uses a 2D character array as a drawing canvas. The canvas is initially filled with the underscore character (_) and graphical objects are drawn using the asterisk character (*).

The editor allows users to create, display, modify, and delete graphical objects through a simple console-based menu interface.

---

## Features

### Drawing Shapes
- Rectangle
- Line
- Triangle
- Circle

### Object Operations
- Add objects to the canvas
- Delete objects from the canvas
- Modify existing objects
- Redraw all objects after modifications

### Display
- Display the current picture on the console
- Canvas represented using a 2D character array

---

## Data Structures Used

### Canvas
A 2D character array is used as the drawing area.

```c
char canvas[ROWS][COLS];
```

### Shape Structure

```c
typedef struct {
    ShapeType type;
    int x1, y1;
    int x2, y2;
    int radius;
    int active;
} Shape;
```

---

## Menu Options

```text
1. Add Object
2. Delete Object
3. Modify Object
4. Display Picture
5. Exit
```

---

## Shape Details

### Rectangle
Drawn using:
- Starting position (x, y)
- Width
- Height

### Line
Drawn using:
- Start point (x1, y1)
- End point (x2, y2)

### Triangle
Drawn using:
- Center position
- Height

### Circle
Drawn using:
- Center point
- Radius

---

## Compilation

Compile using GCC/G++:

```bash
g++ graphics_editor.cpp -o editor
```

If required:

```bash
g++ graphics_editor.cpp -o editor -lm
```

---

## Running the Program

Windows:

```bash
.\editor.exe
```

Linux:

```bash
./editor
```

---

## Sample Execution

```text
===== 2D GRAPHICS EDITOR =====

1. Add Object
2. Delete Object
3. Modify Object
4. Display Picture
5. Exit

Choice: 1

1.Rectangle
2.Line
3.Triangle
4.Circle

Enter Choice: 1

x y width height:
5 5 10 4
```

---

## Concepts Used

- Structures
- Enumerations
- Arrays
- Functions
- Menu Driven Programming
- Computer Graphics Fundamentals
- Character-Based Rendering

---

## Author

Name: Pradip Ghosh

Course: Computer Graphics Laboratory

Project: 2D Graphics Editor using Character Array Canvas