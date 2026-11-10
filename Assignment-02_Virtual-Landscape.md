# Assignment 2: Virtual Landscape

| | |
|---|---|
| **Released** | Tuesday, November 10, 2026 |
| **Due** | Friday, December 11, 2026, 11:59 PM |
| **Weight** | See the course outline |
| **Submit to** | MS Teams, under Assignment 2 |
| **Builds on** | Recitation 06 (OpenGL shaders), Recitations 07 to 09 (Perlin noise, terrain mesh, terrain texturing), and the OpenGL Textures lecture |

| | |
|---|---|
| ![Virtual terrain](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/terrain_final.png "The reference solution with all core requirements") | ![Flythrough](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/terrain_teaser.gif "A flythrough with several advanced features") |
| **Core requirements** | **Core plus advanced features:** fog, clouds, wave displacement, L-system trees, grass and triplanar texturing, with a Bezier flythrough |

---

## 1. What You Will Build

In Assignment 1 you made images by tracing rays, one pixel at a time, on the CPU. In this assignment you switch to the **rasterization pipeline** and the GPU. You will build a real-time virtual world that you can fly through: hills and mountains generated from noise, textured with sand, grass, rock and snow, surrounded by a sky, with animated water.

Nothing in the landscape is modelled by hand. Every hill comes from a **procedural** method: a short piece of code that generates the shape from random numbers. Change one parameter and you get a new world.

The program works in five stages:

1. **Height map (CPU).** Generate Perlin noise, then add several octaves of it together using fractional Brownian motion (fBm). The result is a 2D texture where each texel stores a height.
2. **Grid mesh (CPU).** Build a flat grid of vertices and draw it with triangle strips.
3. **Displacement (vertex shader).** For each vertex, read the height map and push the vertex up by that height. The flat grid becomes a landscape.
4. **Shading (fragment shader).** Compute the surface normal, choose textures by height and slope, and light the terrain with Blinn-Phong.
5. **Scene and camera.** Add water and a sky, and let the user fly through the world with the keyboard and mouse.

### Perlin noise and fBm in one paragraph

Plain random numbers give you static, like an old TV. Perlin noise is smoother: it places a random gradient at each corner of a coarse grid and blends between them, so nearby points get similar values. One layer of Perlin noise looks like gentle rolling hills. Real terrain has detail at every scale: mountains, then ridges on the mountains, then rocks on the ridges. fBm builds this by adding copies of the noise at higher and higher frequency and lower and lower amplitude:

```
fBm(p) = sum over k = 0 .. K-1 of   w_k * perlin( L^k * p )
         with  w_k = L^(-k * H)
```

Here `K` is the number of **octaves**, `L` is the **lacunarity** (how much the frequency grows per octave, usually 2), and `H` controls **roughness** (larger H means each octave contributes less, so the terrain is smoother). Read Musgrave's notes on fBm terrain (refer to Chapter 16, D. S. Ebert, F. K. Musgrave, D. Peachey, K. Perlin and S. Worley. 2003. Texturing and Modeling: A Procedural Approach (3rd ed.). Morgan Kaufmann) before you start.

---

## 2. Core Requirements

The core requirements are worth **70 marks**. Complete them in order: each one builds on the one before it.

| ID | Requirement | Marks |
|---|---|---|
| C1 | Terrain grid mesh with triangle strips | 5 |
| C2 | Perlin noise on the CPU | 10 |
| C3 | fBm height map and vertex displacement | 10 |
| C4 | Surface normals and Blinn-Phong shading | 10 |
| C5 | Texturing by height and slope | 15 |
| C6 | Animated water | 10 |
| C7 | Skybox with a cubemap | 5 |
| C8 | Fly-through camera | 5 |
| | **Total** | **70** |

### C1. Terrain grid mesh (5 marks)

Complete `genTerrainMesh()` in `Terrain.h` (`TODO C1`). Build a flat grid of `GRID_RES x GRID_RES` vertices in the plane `z = 0`, covering `[-5, 5] x [-5, 5]`. The starter code uses `GRID_RES = 512`; use at least 256.

* Give each vertex a position and a texture coordinate `(u, v)` in `[0, 1]`.
* Draw the grid as rows of `GL_TRIANGLE_STRIP`. End each row with a restart index and use `GL_PRIMITIVE_RESTART` so the whole grid is drawn with a single draw call.
* **Check:** run the program and press **F** for wireframe. From this distance the 512 x 512 grid is very dense, so it looks like a fine grey mesh. Long lines across the grid mean a missing or wrong restart index.

![C1](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/terrain_step_1.png "C1: the grid in wireframe")

### C2. Perlin noise (10 marks)

Implement 2D gradient (Perlin) noise in `perlin2D(x, y, period)` in `noise.h` (`TODO C2`). The point `(x, y)` is in lattice units: the cell corners are at whole numbers.

* The random unit gradient at each lattice corner is given: `gradients.at(i, j)`.
* For each texel, compute the dot product between each corner gradient and the vector from that corner to the texel.
* Blend the four values with the quintic fade curve `6t^5 - 15t^4 + 10t^3`.
* The noise must **tile**: wrap the corner indices with `wrap(i, period)`, so the height map has no seam.
* **Check:** until C3 the starter shader colors the flat grid by height: dark is low, light is high. You should see smooth blobs with no visible grid lines.

![C2](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/terrain_step_2.png "C2: one octave of Perlin noise on the flat grid")

### C3. fBm height map and displacement (10 marks)

Implement `fBm(x, y)` in `noise.h` (`TODO C3`) using the formula in Section 1. The starter code fills the height map with it, rescales it to `[-1, 1]`, and uploads it as a one-channel float texture (`GL_R32F`).

* Use at least 5 octaves. The parameters `H_ROUGHNESS`, `LACUNARITY` and `OCTAVES` are at the top of `noise.h`.
* In `Shaders/terrain_vshader.glsl` (`TODO C3`), read the height map at the vertex's `(u, v)` with `textureLod` and move the vertex up by that height times `heightScale`.
* **Check:** you should see large hills with smaller bumps on them. Report the values of `H`, `L` and `K` you used, and include two screenshots with different `H` values in your report.

![C3](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/terrain_step_3.png "C3: fBm height map, displaced, still colored by height")

### C4. Surface normals and shading (10 marks)

Work in `Shaders/terrain_fshader.glsl` (the two `TODO C4` blocks). The grid's original normal is `(0, 0, 1)` everywhere, which is wrong once the vertices have moved. Compute the real normal from the height map using **finite differences**:

```
dz/dx = ( z(u + du, v) - z(u - du, v) ) / (2 du gridSize)
dz/dy = ( z(u, v + dv) - z(u, v - dv) ) / (2 dv gridSize)
n     = normalize( -dz/dx, -dz/dy, 1 )
```

where `z` is the height map value times `heightScale`, `du` and `dv` are one texel, and `du gridSize` is the size of one texel in world units.

* Shade the terrain with **Blinn-Phong** (ambient, diffuse and specular), using a directional light for the sun. Use the same notation as in Assignment 1 (`k_a`, `k_d`, `k_s`, `I_a`, `I`, `p`).
* Multiply the lighting by the texture colour. Do not add it.
* **Check:** slopes that face the sun are bright and slopes that face away are dark. A common bug is a sign error that makes the lighting look inside out. Change `sunDir` in `main.cpp` and confirm the bright side follows it.

![C4](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/terrain_step_4.png "C4: normals and Blinn-Phong shading")

### C5. Texturing by height and slope (15 marks)

Work in `Shaders/terrain_fshader.glsl` (`TODO C5`). The texturing levels `SAND_TOP`, `GRASS_TOP` and `SNOW_LINE` are constants at the top of the shader. Use the tileable textures in `Textures/` (`sand.png`, `grass.png`, `rock.png`, `snow.png`) to colour the terrain. Choose the texture for each fragment from its **height** and its **slope**:

* **Height:** sand near the water line, grass above it, rock higher up, snow on the peaks.
* **Slope** (for example `slope = 1 - n.z`): steep faces show rock, because grass and snow do not stay on cliffs.
* **Blend smoothly** between layers with `smoothstep` or `mix`. There should be no hard lines between sand and grass or between rock and snow.
* Tile the textures: read them at `uv * TEX_REPEAT`, so they repeat many times over the terrain. The starter code loads them with `GL_REPEAT` and mipmaps, so they stay sharp up close and do not shimmer in the distance.
* **Check:** a snowy peak with a steep cliff on one side should show rock on the cliff and snow on the flatter parts.

![C5](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/terrain_step_5.png "C5: texturing by height and slope")

### C6. Animated water (10 marks)

Work in `Shaders/terrain_vshader.glsl` and `Shaders/terrain_fshader.glsl` (`TODO C6`). The sea level is `SEA_LEVEL` in `Terrain.h`. Any terrain below it is under water.

* Clamp the terrain height to sea level in the vertex shader, so the water is a flat surface.
* `water.png` is a **normal map** (as in Recitation 04). Use it for the water normal, give the water its own color (lighter where it is shallow), and shade it with a high specular exponent so the sun makes a bright highlight.
* Animate the water by moving the texture coordinates over time. Overlap **two copies** of the normal map at different scales, moving in different directions, so the motion does not look like a sliding sheet.
* The starter code already passes the time in seconds to the shader, as the uniform `time`.

![C6](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/terrain_step_6.png "C6: water")

![C6 animation](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/terrain_water.gif "C6: close-up of the water, low over a lake, with the normal maps moving over time")

*Close-up view: the camera is low over a lake, so the moving ripples are easy to see. From the default view the motion is much harder to notice.*

### C7. Skybox (5 marks)

Work in `Skybox.h` and `Shaders/skybox_vshader.glsl`, `Shaders/skybox_fshader.glsl` (`TODO C7`). Surround the scene with a large cube textured with an OpenGL **cubemap** (`GL_TEXTURE_CUBE_MAP`) using the `miramar_*.png` images.

* In `Skybox.h`, upload the six faces in the correct order (`+X, -X, +Y, -Y, +Z, -Z`). Seamless filtering is already on.
* In `skybox_vshader.glsl`, remove the translation from the view matrix, so the sky stays at infinity as the camera moves, and put the sky on the far plane. In `skybox_fshader.glsl`, look up the color in the cubemap.
* **Check:** there should be no visible seams at the cube edges, and the horizon of the sky should line up with the horizon of the terrain. Our scene is Z-up but cubemaps follow a left-handed, Y-up convention, so the lookup direction is remapped in the vertex shader ([reference](https://learnopengl.com/Advanced-OpenGL/Cubemaps)).

![C7](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/terrain_step_7.png "C7: the skybox")

### C8. Fly-through camera (5 marks)

Work in `main.cpp`: `updateCamera()`, `keyCallback()` and `cursorPosCallback()` (`TODO C8`).

* **W/S** move forward and backward along the view direction. **A/D** move left and right.
* Dragging with the left mouse button rotates the view (yaw and pitch). Clamp the pitch so the camera cannot flip over.
* The **up/down arrow keys** change the field of view, and the **left/right arrow keys** change the movement speed.
* Movement should not depend on the frame rate. Scale each step by the time since the last frame (`dt` in `updateCamera`).
* Already in the starter code: **R** resets the camera to the reference view, **F** toggles wireframe, **P** saves a screenshot.

---

## 3. Advanced Features (30 marks)

Choose features whose marks add up to **at least 30**. Marks reflect difficulty: **5** for a small extension, **10** for a substantial one, **15** for a hard one. Your core and features together can earn up to **100 marks**. Features beyond 30 marks can earn up to **10 bonus marks** (110 maximum).

Some features are covered in upcoming lectures or recitations: the multifractal terrain, wave displacement and L-system trees. You may build on your recitation code for these. For the rest, the hints below give you the idea, and the references in Section 8 give you the details. If you want to implement a feature not listed here, ask me first. Any nontrivial feature will receive credit.

### Feature menu

| Feature | Marks | Group |
|---|---|---|
| Ridged and hybrid multifractal terrain | 5 | Terrain |
| Triplanar texturing | 5 | Terrain |
| Hydraulic or thermal erosion | 15 | Terrain |
| Wave displacement | 10 | Water |
| Distance fog | 5 | Sky and light |
| Day and night cycle | 10 | Sky and light |
| Procedural clouds | 10 | Sky and light |
| Walking camera | 5 | Camera |
| Bezier flythrough | 5 | Camera |
| Falling snow | 10 | Life and motion |
| Grass or vegetation | 10 | Life and motion |
| L-system trees | 15 | Life and motion |

Add a key to switch each feature on and off, so it can be compared with and without it in the demo.

### Hints

**Ridged and hybrid multifractal terrain (5).** Both replace `fBm()` with a different sum of octaves (Musgrave, chapter 16 of *Texturing and Modeling*).
* *Ridged:* each octave uses `signal = (offset - |perlin|)^2` with `offset = 1`. The crests are where the noise crosses zero. Weight each octave by the previous signal, `weight = clamp(signal * gain, 0, 1)` with `gain = 2`, so the ridges get detail and the valleys stay smooth.
* *Hybrid:* start with `result = perlin + offset` (try `offset = 0.7`, `H = 0.25`). For each next octave, add `weight * signal` and then multiply `weight` by `signal`. Low ground stays smooth and high ground gets rough.
* Rescale the result to `[-1, 1]` as `fBm2D` does, so your texturing levels still work. Show both in your report.

**Triplanar texturing (5).** On a steep cliff, `uv` changes slowly while the surface rises fast, so the texture stretches.
* Read each texture three times, projected along the axes: at `p.yz`, `p.xz` and `p.xy`, where `p` is the world position times a scale.
* Blend the three with weights from the normal: `w = pow(abs(n), vec3(k))`, divided by `w.x + w.y + w.z`. A larger `k` (4 to 8) gives a sharper blend.
* Reference: R. Geiss, *Generating Complex Procedural Terrains Using the GPU*, GPU Gems 3, chapter 1.

**Hydraulic or thermal erosion (15).** Change the CPU height map in `heights` before it is uploaded.
* *Thermal (easier):* for every cell, look at its 8 neighbours. Where the drop to a neighbour is more than a talus threshold, move part of the difference down to it. Repeat 50 to 500 times. Steep slopes crumble into scree.
* *Hydraulic (droplets):* drop many water particles (hundreds of thousands) at random cells. Each one runs downhill along the gradient. It picks up sediment where it speeds up, up to a capacity that grows with speed and slope, and deposits it where it slows down. This carves gullies.
* Show a before and after image from the same view. References: J. Olsen, *Realtime Procedural Terrain Generation*, 2004 (thermal), and H. T. Beyer, *Implementation of a Method for Hydraulic Erosion*, 2015 (droplets).

**Wave displacement (10).** The core water is the flattened terrain, which cannot move. Make the water its own mesh.
* Build a second grid, as in C1, at height `SEA_LEVEL`, with its own shaders. In the terrain vertex shader, stop clamping to sea level so the sea floor stays below.
* In the water vertex shader, add a few waves: `z += A sin(k (D . p) - w t)` with direction `D`, wave number `k = 2 pi / wavelength`, amplitude `A` and speed `w`. Use 3 or 4 waves with different directions and sizes.
* Compute the normal from the derivatives of the same sum, and keep your C6 normal maps on top for the small ripples.
* For **Gerstner waves**, also move the vertices sideways toward the crests: `p.xy += Q A D cos(...)`. Crests get sharper and troughs flatter. Reference: M. Finch, *Effective Water Simulation from Physical Models*, GPU Gems, chapter 1.

**Distance fog (5).** In the fragment shader, blend the final color toward a fog color by the distance `d` from the camera: `f = 1 - exp(-(d * density)^2)`, then `color = mix(color, fogColor, f)`.
* Pick a fog color close to the sky near the horizon, so far mountains fade into the sky and the edge of the world disappears.
* Reference: I. Quilez, *Better fog*, [iquilezles.org/articles/fog](https://iquilezles.org/articles/fog/).

**Day and night cycle (10).** Make the sun direction a function of time, for example an angle `a = 2 pi t / T` with `sunDir = normalize(cos(a), cos(a) * 0.5, sin(a))`.
* Scale the sun light `I` by how high the sun is, and make it warmer (more red) near the horizon. Lower the ambient light `I_a` at night.
* Pass a tint to the skybox shader and multiply the sky color by it, so the sky darkens at night and turns orange at dusk.

**Procedural clouds (10).** Draw one large horizontal quad above the mountains, with blending on (`glEnable(GL_BLEND)`, `glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA)`) and depth writes off.
* Make a tiling fBm texture on the CPU with your own noise. In the fragment shader, read it at two scales, each moving with time.
* Turn the noise into cover with `density = smoothstep(c, c + 0.4, noise)`: a larger `c` gives fewer clouds. Use `density` as alpha.
* Fade the alpha out with distance, so the edge of the quad is never seen. Reference: LearnOpenGL, *Blending*.

**Walking camera (5).** After moving the camera in `updateCamera()`, set `camera.pos.z` to the ground height plus an eye height (for example 0.04).
* The ground height comes from `terrain.heights`: convert the camera's `(x, y)` to a texel position and interpolate the four nearest heights bilinearly. Multiply by `HEIGHT_SCALE`, and use `max(ground, SEA_LEVEL)` over water.
* Move W and S along the horizontal part of `front`, so looking down does not push you into the ground.

**Bezier flythrough (5).** Pick 6 to 10 points around the terrain. Between points `p1` and `p2`, use the cubic Bezier `B(t) = (1-t)^3 b0 + 3(1-t)^2 t b1 + 3(1-t) t^2 b2 + t^3 b3`.
* With `b0 = p1`, `b3 = p2`, `b1 = p1 + (p2 - p0) / 6` and `b2 = p2 - (p3 - p1) / 6`, the curves join smoothly at every point (Catmull-Rom). Loop through the points with time.
* Look along the tangent: aim the camera at a point slightly ahead on the curve. Keep the camera above the ground.
* Reference: Marschner and Shirley, the chapter on curves.

**Falling snow (10).** Draw thousands of small quads that always face the camera (billboards), with one draw call using instancing (`glDrawArraysInstanced`, `glVertexAttribDivisor`).
* Give each flake a random start position and phase in a per-instance buffer. In the vertex shader, move it down with time, add a small sideways sine drift, and wrap it into a box around the camera with `mod`, so it snows wherever you fly.
* Billboard: offset each corner along the camera's right and up vectors, which are the first two rows of `V`.
* Read the height map in the vertex shader and hide flakes where the ground is below the snow line. References: LearnOpenGL, *Instancing* and *Particles*.

**Grass or vegetation (10).** Make a tuft from two crossed quads with a grass texture whose background is transparent. Throw away transparent pixels with `discard` (alpha test).
* Choose positions on the CPU: random `(x, y)`, kept only where your C5 rules give grass (height band and slope). Store them in an instance buffer and draw all tufts with `glDrawArraysInstanced`.
* For wind, move the top two corners sideways with `sin(time + position)`. Reference: LearnOpenGL, *Instancing*.

**L-system trees (15).** Three parts (Prusinkiewicz and Lindenmayer, *The Algorithmic Beauty of Plants*, chapters 1 and 2, free at [algorithmicbotany.org](http://algorithmicbotany.org/papers/#abop)).
1. *Rewrite* a string a few times with rules, for example axiom `FFA` and `A -> [&FA]/////[&FA]///////[&FA]`.
2. *Interpret* it with a 3D turtle: `F` moves forward and draws a branch, `&` pitches down, `/` rolls, `[` saves the turtle and `]` restores it. Make each branch shorter and thinner than its parent.
3. *Build geometry:* a small cylinder for each `F`, and a cluster of leaves at each branch tip. Then place copies of the tree on grassy ground with instancing, each with a random rotation and size.

### What some of the features look like

These come from the reference solution. Yours does not need to match them: they show the effect you are aiming for.

| | |
|---|---|
| ![Ridged](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/feature_ridged.png) **Ridged multifractal** | ![Hybrid](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/feature_hybrid.png) **Hybrid multifractal** |
| ![No erosion](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/feature_erosion_before.png) **Before erosion** | ![Erosion](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/feature_erosion_after.png) **After hydraulic erosion** |
| ![UV](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/feature_triplanar_before.png) **UV texturing on a cliff: stretched** | ![Triplanar](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/feature_triplanar_after.png) **Triplanar texturing** |
| ![Fog](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/feature_fog.png) **Distance fog** | ![Clouds](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/feature_clouds.png) **Procedural clouds** |
| ![Snow](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/feature_snow.png) **Falling snow** | ![Grass](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/feature_grass.png) **Grass tufts** |
| ![Waves](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/feature_waves.png) **Wave displacement** | ![Trees](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/feature_trees.png) **L-system trees** |

Animations:
 
| | | |
|---|---|---|
| ![Wave displacement](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/feature_waves.gif "Wave displacement") | ![Day and night](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/feature_daynight.gif "Day and night cycle") | ![Snow](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/feature_snow.gif "Falling snow") |
| **Wave displacement** | **Day and night cycle** | **Falling snow** |
 
---

## 4. Showcase (Optional, Bonus)

Once your world is working, make it beautiful. Tune your noise parameters, textures, lighting and features to create one scene you are proud of, then record a **30 to 60 second flythrough video** (screen capture is fine) and save your **best screenshot** at 1920 x 1080. For the screenshot, set `WINDOW_WIDTH = 1920, WINDOW_HEIGHT = 1080` at the top of `main.cpp` and press **P**.

![Showcase example](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/showcase_example.png "An example showcase screenshot, 1920 x 1080")

*An example showcase screenshot at 1920 x 1080, from the reference solution: fog, clouds, wave displacement, L-system trees, grass and triplanar texturing.*

Exceptional showcase can earn up to **5 bonus marks**, judged on visual quality and creativity. With your permission, the best showcases will be featured on the course wiki.

This bonus counts toward the same 110 mark maximum as extra features.

---

## 5. Getting Started

### Starter code

The starter code is in the `virtuallandscape` folder of the course repo. Pull the latest version with Git Bash, uncomment `add_subdirectory(virtuallandscape)` in the top-level `CMakeLists.txt`, and regenerate the Visual Studio solution with the CMake GUI.

The code is plain OpenGL, in the same style as Recitation 06, with the same `Helpers/` folder. It compiles and runs as it is: at first you see only a blue sky. Each requirement you complete adds to the picture. The figures under each requirement in Section 2 show what you should see after it.

The starter code is filled with TODO comments, labeled with the requirement they belong to (`TODO C1`, `TODO C2`, ...). Here is where each requirement goes:

| Where | What to do | Requirement |
|---|---|---|
| `genTerrainMesh()` in `Terrain.h` | Build the grid and the triangle strip indices | C1 |
| `perlin2D()` in `noise.h` | Perlin noise | C2 |
| `fBm()` in `noise.h` | fBm | C3 |
| `Shaders/terrain_vshader.glsl` | Displace the vertices, flatten them at sea level | C3, C6 |
| `Shaders/terrain_fshader.glsl` | Normals, shading, texture blending, water | C4, C5, C6 |
| `init()` in `Skybox.h`, `Shaders/skybox_*.glsl` | Load the cubemap and draw the sky | C7 |
| `updateCamera()`, `keyCallback()`, `cursorPosCallback()` in `main.cpp` | Camera controls | C8 |

The settings you will want to play with are constants at the top of the files: the fBm parameters in `noise.h`, the grid, height scale and sea level in `Terrain.h`, and the texturing levels in `terrain_fshader.glsl`.

**Build in Release.** Generating the height map takes well under a second in Release, and several seconds in Debug. In Visual Studio, pick Release in the toolbar.

### Screenshots and videos

Press **P** to save a screenshot next to the executable. You can also render from the command line (in Visual Studio: Project > Properties > Debugging > Command Arguments):

```
virtuallandscape --shot terrain.png                              one frame from the reference view
virtuallandscape --shot top.png --camera 0 -0.01 8.7  0 0.01 0   camera at (0, -0.01, 8.7), looking at (0, 0.01, 0)
virtuallandscape --shot water.png --frames 150                   water_0000.png ... water_0149.png, 30 frames per second
```

Turn recorded frames into a video with `ffmpeg -framerate 30 -i water_%04d.png -pix_fmt yuv420p water.mp4`.

### Suggested timeline

You have a little over four weeks.

* **Week 1:** C1 to C3. You should see a grey, displaced terrain.
* **Week 2:** C4 to C6. Lit, textured terrain with water.
* **Week 3:** C7, C8 and your advanced features.
* **Week 4:** more features, the showcase, and your report.

Commit to Git often. If a feature breaks your program the night before the deadline, you want to be able to go back.

### Debugging tips

* **Black screen?** Read the console: the shader compile log is printed there. Then check that every uniform name in C++ matches the shader exactly.
* **Texture or shader not found?** The `Shaders` and `Textures` folders are copied next to the executable on every build. Run the program from there (Visual Studio does this for you).
* **Visualize intermediate values.** Output the normal (`color = vec4(0.5 * n + 0.5, 1)`), the slope or the height as a colour. This finds most shading bugs in minutes.

---

## 6. Report

Submit a short report (PDF, about 4 to 6 pages including images) with the following:

1. **Summary:** a table listing every core requirement and feature, whether it is complete, partial or not attempted, and the marks you claim.
2. **Screenshots:** at least one for each core requirement and each feature, with a one-line caption.
3. **Noise parameters:** the values of `H`, `L`, `K`, the height scale and sea level you used, and the two screenshots for C3 comparing different `H` values.
4. **Implementation notes:** for each feature, a short explanation of how you implemented it and any problems you ran into.
5. **Performance:** your grid resolution, height map resolution, and frame rate on your machine (and on the lab machines, if you tested there).
6. **Known issues:** anything that does not work as it should. Honest reporting of a bug costs fewer marks than a bug we find ourselves.
7. **AI use declaration:** you may use AI tools, as long as you declare what you used them for. Include a table with these columns:

   | Tool | File and function | Exact prompts | How you used the output |
   |---|---|---|---|

   Also mark AI-assisted code in your source files with a comment such as `// AI-assisted: see report, row 3`. If you did not use AI tools, write "No AI tools were used."
8. **References:** list every book, paper, web page and piece of code you used, in the **ACM Transactions on Graphics (ACM TOG) reference style**.

---

## 7. Submission

Submit a single ZIP file named `Lastname_A02.zip` (for example, `Poovvancheri_A02.zip`) to MS Teams, under Assignment 2. It should contain:

```
Lastname_A02/
  virtuallandscape/      all source, header and shader files, and your CMakeLists.txt
  Textures/              any textures you added or changed
  screenshots/           your report screenshots, and the showcase screenshot
  video.mp4              showcase flythrough (optional), or a link in readme.txt
  report.pdf
  readme.txt             how to build and run, controls, and anything we need to know
```

Do **not** include your `build/` folder, `.vs/` folder or executables. If your video is too large for Teams, upload it to OneDrive and put the link in `readme.txt`.

Your project must build on the lab machines (Visual Studio Community 2019, CMake GUI) with no extra downloads. If you use a library that is not in `external/`, include it and explain why in `readme.txt`.

**Demo.** You may be asked to run your program and explain your code. You are responsible for understanding everything you submit, including any code written with AI help. Marks for a feature you cannot explain may be removed.

**Late submissions** follow the policy in the course outline.

---

## 8. References

* D. S. Ebert, F. K. Musgrave, D. Peachey, K. Perlin and S. Worley. 2003. *Texturing and Modeling: A Procedural Approach* (3rd ed.). Morgan Kaufmann.
* K. Perlin. 2002. Improving noise. *ACM Transactions on Graphics* 21, 3, 681 to 682.
* F. K. Musgrave. Notes on fractal terrain. [PDF](https://www.classes.cs.uchicago.edu/archive/2015/fall/23700-1/final-project/MusgraveTerrain00.pdf)
* S. Marschner and P. Shirley. 2021. *Fundamentals of Computer Graphics* (5th ed.). CRC Press. Chapters on texture mapping and the graphics pipeline.
* J. de Vries. LearnOpenGL: Cubemaps, Blending, Instancing, Particles. [learnopengl.com](https://learnopengl.com)
* P. Prusinkiewicz and A. Lindenmayer. 1990. *The Algorithmic Beauty of Plants*. Springer. [Free PDF](http://algorithmicbotany.org/papers/#abop)
* R. Geiss. 2007. Generating complex procedural terrains using the GPU. In *GPU Gems 3*, chapter 1.
* M. Finch. 2004. Effective water simulation from physical models. In *GPU Gems*, chapter 1.
* J. Olsen. 2004. *Realtime Procedural Terrain Generation*. University of Southern Denmark.
* H. T. Beyer. 2015. *Implementation of a Method for Hydraulic Erosion*. Bachelor's thesis, Technical University of Munich.
* I. Quilez. Better fog. [iquilezles.org/articles/fog](https://iquilezles.org/articles/fog/)

---

## 9. Acknowledgements

This assignment builds on the procedural terrain assignment from the previous offering of this course. Its requirements, features and marking scheme were modified by the course instructor, and the starter code was rewritten in plain OpenGL, in the style of Recitation 06. In preparing this wiki page, and the assignment, LLMs were used as assistants for drafting text and generating parts of the code. All AI-assisted material was reviewed, tested and revised before release.

