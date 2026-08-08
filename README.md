# 🌅 OpenGL Computer Graphics Project

An interactive 2D computer graphics scene developed using **C++ and OpenGL/GLUT** for a Computer Graphics course project.

The project presents a (Village Scenery) coastal landscape containing the sky, sun, clouds, sea, animated water waves, boats, houses, trees, hills, and a windmill.

The scene also includes interactive controls and multiple animations to create a dynamic environment.

---

# 🛠️ Technologies Used

### Programming Language

* C++

### Graphics Library

* OpenGL
* GLUT / FreeGLUT
* GLU

### Development Environment

* Code::Blocks

### Additional Libraries

* `<iostream>`
* `<math.h>`

---

# 🚀 Features

### 🌅 Day & Night Scene

* Daytime environment with:

  * Blue sky
  * Sun
  * White clouds
  * Blue sea

* Nighttime environment with:

  * Dark sky
  * Moon
  * Stars
  * Darker clouds
  * Darker sea

* Switch between day and night using the keyboard.

---

### 🌊 Animated Water Waves

* Water is represented using multiple sine-wave curves.
* Waves are generated mathematically using the `sinf()` function.
* Multiple wave lines are placed across the sea.
* The waves continuously move using a changing phase offset.
* The animation is refreshed approximately every 16 milliseconds.

The wave equation used is:

```cpp
y = baseY + 0.3f * sinf(x + waveOffset);
```

---

### ☁️ Animated Clouds

* Clouds are constructed using multiple spheres.
* Multiple cloud groups are placed throughout the sky.
* Clouds continuously move horizontally across the scene.
* When the clouds reach the boundary, they are repositioned to the opposite side to create continuous movement.

---

### 🚤 Animated Boats

The scene contains two animated boats:

#### Boat 1

* Moves from left to right.
* Movement speed can be changed by the user.
* Automatically returns to the opposite side after leaving the screen.

#### Boat 2

* Moves from right to left.
* Uses a separate animation timer.
* Continuously loops across the scene.

---

### 🌪️ Animated Windmill

* A windmill is included in the landscape.
* The blades are constructed using OpenGL polygons.
* The blades rotate around the central hub.
* Rotation is controlled using `glRotatef()`.
* The rotation angle is continuously updated using a GLUT timer.

---

### 🏡 Landscape Elements

The environment contains multiple manually designed graphical elements including:

* Houses
* Trees
* Hills
* Green land/soil
* Sea
* Clouds
* Sun
* Moon
* Stars
* Windmill
* Boats

---

# 🎮 Controls

| Control            | Action                |
| ------------------ | --------------------- |
| ⬆️ Up Arrow        | Switch to Day Scene   |
| ⬇️ Down Arrow      | Switch to Night Scene |
| `S`                | Stop Boat 1           |
| `R`                | Resume Boat 1         |
| Left Mouse Button  | Increase Boat 1 speed |
| Right Mouse Button | Decrease Boat 1 speed |

---

# 🎬 Animations

The project uses multiple independent GLUT timer functions to control different animations.

### 🌊 Water

```cpp
glutTimerFunc(16, update, 0);
```

Updates the sine-wave phase continuously to create moving water.

### 🚤 Boat 1

```cpp
glutTimerFunc(20, update1, 0);
```

Controls the left-to-right movement of Boat 1.

### 🚤 Boat 2

```cpp
glutTimerFunc(20, update2, 0);
```

Controls the right-to-left movement of Boat 2.

### 🌪️ Windmill

```cpp
glutTimerFunc(10, update3, 0);
```

Continuously updates the windmill rotation angle.

### ☁️ Clouds

```cpp
glutTimerFunc(20, update4, 0);
```

Controls the horizontal movement of the clouds.

---

# 🔧 OpenGL Concepts Used

### 🟦 2D Coordinate System

The scene uses an orthographic 2D projection:

```cpp
gluOrtho2D(-12, 38, -19, 14);
```

This defines the visible coordinate range of the scene.

---

### 🔺 OpenGL Primitives

Different OpenGL primitives are used to construct the environment:

* `GL_POLYGON`
* `GL_QUADS`
* `GL_TRIANGLES`
* `GL_LINE_STRIP`

---

### 🔄 Transformations

The project uses OpenGL transformations to position and animate objects:

```cpp
glTranslatef()
glRotatef()
```

Translation is used for objects such as boats and clouds, while rotation is used for the windmill.

---

### 💾 Matrix Stack

```cpp
glPushMatrix();
glPopMatrix();
```

These functions are used to save and restore transformation states so that transformations applied to one object do not unintentionally affect other objects.

---

### 🔢 Mathematical Wave Generation

The water waves are generated using the mathematical sine function:

```cpp
sinf(x + waveOffset)
```

The `waveOffset` variable is continuously changed to create the animation effect.

---

### ⏱️ GLUT Timers

Multiple GLUT timers are used to independently control the animations:

```cpp
glutTimerFunc()
```

Each timer repeatedly calls its corresponding update function.

---

### 🖱️ Mouse Input

Mouse input is used to control the speed of Boat 1.

```cpp
glutMouseFunc(handleMouse);
```

---

### ⌨️ Keyboard Input

Two types of keyboard input are used:

* Special keys for day/night switching
* Normal keyboard keys for controlling Boat 1

```cpp
glutSpecialFunc(SpecialInput);
glutKeyboardFunc(handleKeypress);
```

---

# ⚙️ How to Run the Project

### Make sure you have

* Windows
* Code::Blocks
* C++ compiler
* OpenGL
* GLUT / FreeGLUT

---

## 1️⃣ Download or Clone the Repository

Clone the repository or download the project files from GitHub.

---

## 2️⃣ Open the Code::Blocks Project

Open the `.cbp` project file in Code::Blocks.

**Important:** Open the `.cbp` file rather than opening `main.cpp` directly, because the project file contains the required build and linker configuration.

You can do it in this steps: 
* Open CodeBlocks.
* Drag the .cbp file inside CodeBlocks (open it).
* It should open the project there with all linkers configured.

---

## 3️⃣ Build and Run

After the .cbp is set in Code::Blocks:

```text
Click Build → Build and Run
```

or press:

```text
F9
```

The OpenGL window should open and display the animated scene.

---

# 📚 What I Learned

* Creating 2D graphical scenes using OpenGL
* Using OpenGL primitives to construct objects
* Working with a 2D orthographic coordinate system
* Applying translation and rotation transformations
* Using `glPushMatrix()` and `glPopMatrix()` for independent object transformations
* Creating animations using GLUT timers
* Implementing keyboard and mouse interaction
* Creating mathematical animations using sine functions
* Understanding phase shifting for wave animation
* Managing multiple animations simultaneously
* Designing a complete graphical environment using basic OpenGL shapes

---

# 🚀 Future Improvements

* Add more realistic water wave effects
* Add lighting and shading
* Improve object textures and details
* Add smoother cloud and boat animations
* Add keyboard controls for individual animations
* Add adjustable windmill rotation speed
* Add weather effects such as rain
* Add a gradual animated day-to-night transition instead of instant scene switching
* Improve responsiveness for different window sizes
* Add background sounds and environmental effects

---

# 🎥 Project Preview
  ```Day and Night animation```
<p align="center">
  <img width="800" height="432" alt="0808-1-ezgif com-optimize" src="https://github.com/user-attachments/assets/1d1c9a5b-8fbd-4720-8447-f808e0fb31c5" />
</p>

  ```Boat control with keys```
<p align="center">
  <img width="800" height="432" alt="0808-2-ezgif com-optimize" src="https://github.com/user-attachments/assets/e5491327-2ab8-4864-8551-a48724355eb3" />
</p>
