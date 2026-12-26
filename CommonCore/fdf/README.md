<h1 align="center">🗺️ FDF - Wireframe Map Visualization </h1>
<p align="center"> 3D map visualisation using a graphical interface built with the MiniLibX library. </p>

The interface reads a map file containing elevation values and transforms it into a 3D wireframe representation using isometric projection. The map is rendered inside a graphical window, allowing the user to interact with it through movement and zoom controls.

--------------------------------------------------------
<h2> 🎯 Project Objetives </h2>

* Parse map files containing elevation coordinates.
* Represent map data using a coordinate matrix.
* Transform 3D coordinates into 2D screen matrix.
* Render wireframe maps using Bresenham's line algorithm.
* Implement an isometric projection.
* Create a graphical interface using MiniLibX.
* Add interactive translation and zoom controls.

--------------------------------------------------------

<h2> 🚀 Features </h2>

* 3D Wireframe Visualization
  - Displays elevation maps as a 3D wireframe.
* Isometric Projection
  - Converts 3D coordinaates into a 2D representation.
* Line Rendering
  - Connects neighbouring map points using Bresenham's algorithm.
* Zoom Control
  - Allows the user to zoom in and out.
* Graphical Interface
  - Renders the map inside a MiniLibX window.

--------------------------------------------------------

<h2> ⚙️ Technologies </h2>

* Language: C
* Graphic Library: MiniLibX
* Mathematics: Trigonometry and geometric transformations
* Algorithms: Bresenham's Line Algorithm
* System: UNIX/Linux

--------------------------------------------------------

<h2> 🖥️ MiniLibx</h2>
MiniLibX is a lightweight graphical library used to create windows, render mages and handle graphical events.

<h3> Window Management</h3>

| Function               | Description                              |
|------------------------|------------------------------------------|
| `mlx_init()`           | Initialises the graphical connection.    |
| `mlx_new_window()`     | Creates a new graphical window.          |
| `mlx_destroy_window()` | Destroys the graphical window.           |

<h3> Image Management</h3>

| Function                    | Description                                               |
|-----------------------------|-----------------------------------------------------------|
| `mlx_new_image()`           | Creates an image buffer.                                  |
| `mlx_get_data_addr()`       | Retrieves the image memory address and pixel information. |
| `mlx_put_image_to_window()` | Displays an image inside the graphical window.            |

<h3> Text Rendering</h3>

| Function                    | Description                                               |
|-----------------------------|-----------------------------------------------------------|
| `mlx_string_put()`          | Displays text inside the window.                          |

<h3> Event Handling</h3>

| Function          | Description                                               |
|-------------------|-----------------------------------------------------------|
| `mlx_loop_hook()` | Registers a function to be called during the event loop.  |
| `mlx_loop()`      | Starts the graphical event loop.                          |

--------------------------------------------------------

<h2>🧭 Project Workflow</h2>

1. MiniLibx Setup
   * Initialize the graphical connection.
   * Create the window and image buffer.
   * Prepare the event loop.
2. Map Parsing
   * Read the input file.
   * Extract elevation values.
   * Store the map data in a coordinate matrix.
3. Coordinate Transformation
   * Convert grid coordinates into 3D points.
   * Apply the isometric projection.
   * Calculate the final screen positions.
4. Wireframe Rendering
   * Connect neighbouring points horizontally and vertically.
   * Draw the lines Bresenham's algorithm.
5. User Interaction
   * Handle keyboard events.
   * Apply translation and zoom.
   * Redraw the map after changes.

--------------------------------------------------------

<h2>📐 Isometric Projection</h2>

Isometric is a geometric transformation used to represent a three-dimensional object on a two-dimensional surface.

Each map points contais three coordinates:

* **X** - Horizontal position
* **Y** - Vertical position
* **Z** - Elevation

The projection transforms the original coordinates into screen coordinates using trigonometric calculations.

A common isometric transformation is:

```
void isometric(t_point *dot, double angle) 
{
  double x;
  double y;

  x = dot->x;
  y = dot->y;
  dot->x = (x - y) * cos(angle);
  dot->y = (x + y) * sin(angle) - dot->z;
}
```

This angle is commonly set to approximately 30 degrees.

The elevation value z affects the vertical position of the point, creating the visual depth of the map.

-------------------------------------------------------------

<h2>🔢 Bresenham's Line Algorithm</h2>

Bresenham's algorithm is used to draw straight lines between two points efficiently.

It determines which pixels should be drawn to approximate a line between the starting and ending coordinates.

<h3> Main Calculations</h3>

```
dx = abs(x2 - x1);
dy = abs(y2 - y1);
```

The algorithm calculates the horizontal and vertical distances and determines the direction of movement along each axis.

<h3>Drawing Process</h3>

1. Calculate the diferences between the starting and ending coordinates.
2. Determine the direction of movement.
3. Initialize the error value.
4. Draw the current pixel.
5. Update the coordinates and error value.
6. Continue until the endpoint is reached.

This process is repeated for each pair of neighbouring map points, generating the complete wireframe structure.

----------------------------------------

<h2>🗺️ Map Rendering</h2>
The map is represented as a matrix of points.

Each point is projected into 2D screen coordinates before being connected to its neighbouring points.

The rendering process connects:

* **Horizontal neighbours** - Points belonging to the same row.
* **Vertical neighbours** - Points belonging to consecutive rows.

The resulting lines form the wireframe representation of the map.

To center the map inside the window, screen coordinates are adjusted using the window dimensions and translation offsets.

----------------------------------------

<h2> 🎮 Translation and Zoom</h2>
<h3> Translation</h3>

Translation allows the user to move the map horizontally and vertically without modifying its original coordinates.

```
screen_x += WIN_WIDTH / 2 + x_translate;
screen_y += WIN_HEIGHT / 2 + y_translate;
```

The translation offsets control the map's position inside the graphical window.

<h3>Zoom</h3>
Zoom changes the scale of the map by multiplying the projected coordinates by a zoom factor.

```
screen_x *= zoom;
screen_y *= zoom;
```

Increasing the zoom factor enlarges the map, while decreasing it makes the map smaller.

Keyboard controls can be used to adjust the zoom factor and translation offsets interactively.

-------------------------------------------------

<h2>🛠️ Skills Developed</h2>

* Parsing and processing structured map data
* Working with 2D and 3D coordinate systems
* Geometric transformations and isometric projection
* Trigonometry and mathematical calculations
* Line-drawing algorithms
* Graphics programming with MiniLibX
* Event handling and keyboard interaction
* Memory management in C

--------------------------------------------------

<h2>💡 Key Takeaways</h2>

The FDF project combines mathematical concepts, low-level programming and graphical rendering to transform elevation data into an interactive 3D wireframe visualization.

It provides practical experience with coordinate systems, projection techniques, drawing algorithms and graphical event management in C.
