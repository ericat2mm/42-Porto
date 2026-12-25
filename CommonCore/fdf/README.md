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

## 🔢 Algoritmo de Bresenham

O algoritmo de **Bresenham** é utilizado para desenhar linhas entre os pontos do mapa de forma eficiente:

1. **Cálculos:**
   - `Δx = x2 − x1`
   - `Bigger = max(Δx, Δy)`
   - `P_a = Δx / Bigger`
   - `P_b = Δy / Bigger`

2. **Desenho de Linha:** 
   - Continuar somando `P_a` e `P_b` aos pontos iniciais até alcançar o ponto final.

---

## 🗺️ Projeção Isométrica

A projeção isométrica é uma transformação que rotaciona os pontos 3D para exibição 2D, aplicando rotações nos eixos **X** e **Y**. A rotação no eixo **Z** é descartada.

- **Rotação de 35.264°** no eixo **X**.
- **Rotação de 45°** no eixo **Y**.

Função de transformação isométrica:

```c
void isometric(t_point *dot, double angle) {
  dot->x = (dot->x - dot->y) * cos(angle);
  dot->y = (dot->x + dot->y) * sin(angle) - dot->z;
}
```
→ Projeção de ponto
Calculate for each point:
x(2D) = x'− z′
y(2D) = y' - z′

→ Draw map
- To print the map centered in the middle of the window, we need to subtract half of the map's width from x and half of the map's height from y

```c
void draw(t_point **matrix, t_fdf *data)
{
  int y;
  int x;

  y = 0;
  while (matrix[y])
  {
    x = 0;
    while (1)
    {
      if (matrix[y + 1)
        draw_line(matrix[x][y], matrix[y+1][x], data);
      if (!matrix[y][x].is_last)
        draw_line(matrix[y][x], matrix[y][x+1], data);
      if (matrix[y][x].is_last)
        break ;
      x++;
    }
    y++;
}
push_image_to_window(dat
menu(data);
}
```

→ Translation
- Add two variables to the structure: direction y and direction x

`a→x += WIN_WIDTH / 2 + x_translate;`
`b→x += WIN_WIDTH / 2 + x_translate;`
`a→y += WIN_HEIGHT / 2 + y_translate;`
`b→y += WIN_HEIGHT / 2 + y_translate;`

→ Zoom
- The same applies to zoom.
Choose a pair of keys that, whenever pressed, will increase or decrease the zoom factor mentioned earlier, depending on whether you want to zoom in or out.
