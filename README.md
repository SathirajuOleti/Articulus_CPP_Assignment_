# Articulus C++ Assignment

**Candidate Name:** Sathi Raju Oleti  
**Project:** Software Engineer (C++) Assignment  
**Language:** C++17  
**Graphics Library:** OpenGL and GLUT  
**IDE:** Visual Studio 2022  
**Platform:** Windows (Win32)

## 1. Project Overview

This project implements two independent graphics applications using C++, OpenGL and GLUT.

The applications extend the company-provided Canvas framework and demonstrate grid-based circle rasterization, least-squares circle fitting, geometric calculations and interactive graphics programming.

### Problem 1: Circle Rasterization

The application allows users to draw a circle using the mouse and identifies grid points that represent its circumference.

**Features:**
- Displays a centered 20 × 20 grid containing 400 points.
- Supports mouse-based circle drawing.
- Updates the circle radius during mouse dragging.
- Highlights representative grid points in blue.
- Draws the original circle with a thick blue outline.
- Displays inner and outer boundary circles using thin red outlines.
- Resets the previous result when a new circle is started.

### Problem 2: Best-Fit Circle

The application calculates a mathematical circle that best fits user-selected grid points.

**Features:**
- Displays a 20 × 20 grid.
- Supports point selection and deselection using mouse clicks.
- Press `G` to calculate and display the best-fit circle.
- Press `C` to clear selected points and reset the result.
- Handles insufficient, collinear and numerically unstable inputs.

### Extra Credit: Best-Fit Ellipse

An optional ellipse-fitting feature is also implemented.

**Features:**
- Select multiple grid points.
- Press `E` to calculate the best-fit ellipse.
- Calculate the ellipse center, major and minor axes, and rotation angle.
- Display the fitted ellipse.

## 2. Technologies Used

- C++17
- Object-Oriented Programming
- OpenGL
- GLUT (OpenGL Utility Toolkit)
- Visual Studio 2022
- Windows SDK
- Gaussian elimination and least-squares numerical methods
- Householder QR decomposition
- Gauss–Newton optimization

No additional third-party mathematical libraries are required.

## 3. Project Structure

```text
Articulus_CPP_Assignment/
│
├── Articulus.sln
│
├── Assignment/
│   ├── main.cpp
│   ├── Canvas.h
│   ├── Canvas.cpp
│   ├── MyCanvas.h
│   ├── MyCanvas.cpp
│   ├── Grid.h
│   ├── Grid.cpp
│   ├── Geometry.h
│   ├── CircleRasterizer.h
│
