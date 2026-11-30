# Recitation 9: Sky, Camera and Trees

## Objectives

In Recitation 8 you lit the island, painted it and gave it a moving sea. It still floats in a flat, empty colour, and you can only look at it from one spot. This week it gets a **real sky**, a **camera you can fly**, and a small **forest** of trees that grow from a few rules.

The ideas behind this recitation come from three lectures. Keep them open while you work:

* **The OpenGL Textures lecture:** textures and texture units, used for the cube map in Task 1.
* **The Viewing lecture:** the view matrix, `lookAt`, and the perspective projection, used in Tasks 1 and 2.
* **The L-systems lecture:** rewriting and the turtle, used in Task 3.

In this recitation you will:

1. Put a **cube map skybox** around the world: upload its six faces, keep it centered on the camera, and push it to the far plane.
2. Write a **fly-through camera**: W, A, S and D move it, and dragging with the mouse turns it.
3. Grow **trees with an L-system**: rewrite a string, then read it with a 3D turtle (advanced).

This is the last of three recitations that build up to Assignment 2. The assignment asks for the same ideas in a different form: its sky lives in another file and is set up for a different "up", its camera has more controls and does not depend on the frame rate, and its trees are placed by its texturing rules. So reuse the ideas from today, not the code as it is.

Figure 1 is what you will have at the end.

![alt text](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/forest_final.png "Figure 1: The finished scene: the island of Recitation 8 under an evening sky, with a forest of L-system trees.")

---

## 1. Getting the new exercise

**You already have the repository. Do not clone it again.** Open Git Bash inside your `GraphicsLab2026` folder and run these four commands in order:

```bash
git add island
git commit -m "my island works"
git checkout -- CMakeLists.txt
git pull
```

* `git add island` and `git commit` save last week's work into your own local history.
* `git checkout -- CMakeLists.txt` restores my version of the top-level `CMakeLists.txt`, which has the line for this week's exercise.
* `git pull` downloads this week's exercise, the `forest` folder.

Be careful with the third command. Typing `git checkout -- .` with a dot discards your changes to **every** file.

---

## 2. Building

1. Open the CMake GUI, point it at your `GraphicsLab2026` folder and its `build` folder as before, and click **Configure**, then **Generate**. This makes the new `forest` project appear.
2. Click **Open Project** to open the solution in Visual Studio 2019.
3. In the Solution Explorer, right-click `forest` and choose **Set as Startup Project**.
4. Choose **Release**, then build and run with `Ctrl+F5`.

The program opens an 800 x 800 window called *Recitation 09: Forest*. There are four shader programs this week: the sky, the terrain, the water and the trees. So the console shows the three lines four times:

```
Compiling Vertex shader: Success
Compiling Fragment shader: Success
Linking shader program: Success
```

The first block is the sky, then the terrain, the water and the trees. If a shader has a mistake, it prints `Failed:` with the GLSL compiler's message and a line number, and the program closes.

After the four blocks, the console prints one line for each kind of tree:

```
broadleaf: 3 symbols, 0 branches, 0 leaf clusters
conifer: 2 symbols, 0 branches, 0 leaf clusters
```

These numbers grow when you do Task 3.

The shaders and the textures are copied next to the program (into `build/forest/Release`) every time you build. So after you edit a `.glsl` file, build again (`Ctrl+F5` does that) before you run.

---

## 3. The starter code

**Build and run the starter code before you change anything.** You should get Figure 2: the island of Recitation 8 in front of a grey background, with a black box behind it. That is expected. The grey is the clear colour: you see it wherever nothing is drawn. The black box is the sky. It is a cube of size 2 at the middle of the world, and it has no pictures yet.

![alt text](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/forest_initial.png "Figure 2: The starter code output: the island, a grey background, and the sky as a black box behind the island.")

Before Task 2 the camera cannot move. So every figure up to Task 2 shows the start view, and the start view was chosen to show the sky.

### 3.1 The files

| File | What it does | Status |
|---|---|---|
| `main.cpp` | Opens the window, reads the keys and the mouse, and draws everything in order. | given |
| `Sky.h` | The sky: the cube map and the cube it is drawn on. | Task 1a |
| `Shaders/sky_vshader.glsl` | Places the sky cube around the camera and on the far plane. | Tasks 1b and 1c |
| `Shaders/sky_fshader.glsl` | Reads the cube map. | given |
| `FlyCamera.h` | The camera: where it is, and where it looks. | Task 2 |
| `LSystem.h` | The L-system: rewriting and the turtle. | Task 3 |
| `TreeMesh.h` | The cylinder for a branch and the leaf clusters, merged into one mesh per tree. | given |
| `Forest.h` | The two kinds of tree, where they grow, and the instanced drawing. | given |
| `Shaders/tree_vshader.glsl`, `tree_fshader.glsl` | Places each tree and lights it. | given |
| `Terrain.h`, `Water.h`, `Grid.h`, `Texture.h` | The island of Recitation 8. | given |
| `Shaders/terrain_*.glsl`, `water_*.glsl` | Your shaders of Recitation 8, finished, with two small additions (Section 3.3). | given |
| `Textures/` | The textures of Recitation 8, and the six faces of the sky. | given |
| `Helpers/` | The same helpers as in Recitation 8. | given |

The six faces of the sky, `sky_px.png` to `sky_nz.png`, were computed by a short program, not photographed. So they are free to use.

### 3.2 The keys and the mouse

| Key | What it does |
|---|---|
| **W**, **A**, **S**, **D** | fly forward, left, back and right (Task 2) |
| drag with the **left** mouse button | look around (Task 2) |
| **1**, **2**, **3** | Perlin noise, fBm, ridged multifractal |
| **Up**, **Down** | one more, or one fewer, octave |
| **N** | a new forest: the trees grow at new random spots |
| **F** | wireframe on and off |
| **P** | save a screenshot |
| **Esc** | quit |

**P** saves `screenshot_000.png`, then `screenshot_001.png`, and so on, next to the program in `build/forest/Release`. Rename each one to the file name asked for in Sections 8 and 9.

When the terrain changes (keys 1, 2, 3, Up and Down), the trees are planted again, on the new land.

### 3.3 What is new in the scene

The terrain and the water are your finished Recitation 8, with the waves always on. Two things are new, and both are given. They only show up after Task 1, because until then the sky is black.

1. **The sky behind a point.** For a point at `fragPos`, the camera looks along the direction `fragPos - viewPos`. The sky in that direction is what you would see there if the point were not in the way. The terrain, the water and the trees read the sky in that direction and fade into it a little with distance (haze). Near the edge of the world they fade into it completely. So the island sits in the open sea of the sky, with no visible edge.
2. **The water reflects the sky.** The water reads the sky in the **reflected** direction, `reflect(-v, n)`. A Fresnel factor makes the reflection weak when you look straight down at the water and strong at a grazing angle, as on a real lake.

Both read the cube map with a direction. That is the whole idea of a cube map, and Task 1 builds it.

### 3.4 How the scene is drawn

The world is Z-up, as in Recitations 7 and 8. `display()` in `main.cpp` draws, in this order:

1. **The terrain** and **the trees**. They are opaque.
2. **The sky.** It comes after everything opaque, so the depth test lets it fill only the pixels that nothing covered.
3. **The water.** It is see-through, so it comes last: it blends with whatever is behind it, the ground or the sky.

---

## 4. Task 1: A cube map skybox  (25%)

The sky is very far away. You can fly as far as you like and it never comes closer. We fake that with a **cube map**: a texture made of six square images, one for each face of a cube around the camera.

Task 1 has three small steps. Task 1a (C++) gives the cube map its six images. Tasks 1b and 1c (one line of GLSL each) place the cube so that it looks like a sky. You do not need to know cube maps or these OpenGL commands already: Sections 4.1 and 4.2 explain everything Task 1a uses.

### 4.1 What a cube map is

Imagine you stand in the middle of a big cube. Six photographs of the sky are glued on its inside walls: one in front, one behind, one on each side, one above and one below. Wherever you look, your line of sight hits exactly one wall, at exactly one spot. The colour there is the sky in that direction. A cube map stores those six photographs. You ask it for a **direction**, and it gives back the colour on the wall in that direction.

That is the only difference from the textures of Recitation 8. A 2D texture is read with a point (u, v) on the image: `texture(grassTex, uv)`. A cube map is read with a direction (x, y, z): `texture(sky, dir)`.

**The cube in `Sky.h`.** Figure 3a shows the cube that is drawn for the sky. It is given in `Sky.h` as `SKY_CUBE_VERTICES` (8 corners) and `SKY_CUBE_INDICES` (12 triangles, 2 per face). It is centered at the origin, and each side goes from -1 to 1, so each side is 2 units long. As in Recitations 7 and 8, z is up.

![alt text](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/forest_cube.png "Figure 3: (a) The sky cube of Sky.h, centered at the origin, with its corners 0 to 7 and the x, y and z axes. (b) Its six faces, with the number i of each face, and one direction that reads the +z face.")

| Corner | x | y | z | | Corner | x | y | z |
|---|---|---|---|---|---|---|---|---|
| 0 | -1 | -1 | -1 | | 4 | -1 | -1 | 1 |
| 1 | 1 | -1 | -1 | | 5 | 1 | -1 | 1 |
| 2 | 1 | 1 | -1 | | 6 | 1 | 1 | 1 |
| 3 | -1 | 1 | -1 | | 7 | -1 | 1 | 1 |

Corners 0 to 3 are the bottom (z = -1), and 4 to 7 the top (z = 1), each right above the one with 4 less. Each face is two triangles. For example the top face, z = 1, is the triangles (4, 5, 6) and (6, 7, 4).

Because the cube is centered at the origin, **each corner is also a direction**: corner 6, (1, 1, 1), is the direction "up, toward +x and +y". The sky shaders use this in Task 1b.

**Which face does a direction read?** The component with the **largest size** picks the axis, and its sign picks the + or - face. The GPU does this for you, inside `texture()`. Three examples:

| Direction | Largest size | Face |
|---|---|---|
| (0.5, 0.25, **1.0**) | z = 1.0 | +z, the sky above (Figure 3b) |
| (**-2**, 1, 0.5) | x = -2 | -x |
| (0.3, **-0.9**, 0.2) | y = -0.9 | -y |

The two other components, divided by the largest size, give the spot on that face. So the length of the direction does not matter: (1, 0.5, 2) reads the same texel as (0.5, 0.25, 1).

**The six faces and their numbers.** OpenGL gives each face a name. The six names are whole numbers that follow each other, in this fixed order:

| i | Name of the face in OpenGL | Face | File (in `SKY_FACES[i]`) | What our sky shows there |
|---|---|---|---|---|
| 0 | `GL_TEXTURE_CUBE_MAP_POSITIVE_X` | +x | `Textures/sky_px.png` | horizon, toward the east |
| 1 | `GL_TEXTURE_CUBE_MAP_NEGATIVE_X` | -x | `Textures/sky_nx.png` | horizon and the sun, toward the west |
| 2 | `GL_TEXTURE_CUBE_MAP_POSITIVE_Y` | +y | `Textures/sky_py.png` | horizon, toward the north |
| 3 | `GL_TEXTURE_CUBE_MAP_NEGATIVE_Y` | -y | `Textures/sky_ny.png` | horizon, toward the south |
| 4 | `GL_TEXTURE_CUBE_MAP_POSITIVE_Z` | +z | `Textures/sky_pz.png` | the sky above |
| 5 | `GL_TEXTURE_CUBE_MAP_NEGATIVE_Z` | -z | `Textures/sky_nz.png` | the sea below |

Because the names follow each other, face number i is simply `GL_TEXTURE_CUBE_MAP_POSITIVE_X + i`. For example, `GL_TEXTURE_CUBE_MAP_POSITIVE_X + 4` is `GL_TEXTURE_CUBE_MAP_POSITIVE_Z`. The array `SKY_FACES` in `Sky.h` lists the six files in the same order. This is what makes one loop enough in Task 1a.

Figure 4 shows the six images.

![alt text](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/forest_cubemap.png "Figure 4: The six faces of the sky, in the order of GL_TEXTURE_CUBE_MAP_POSITIVE_X + i, each as it is stored in its file.")

Some faces in Figure 4 look turned: the horizon runs up and down on the +x and -x faces. That is fine, and you must not turn them. OpenGL fixes how each face is laid out, and its layout was made with y as "up". Our faces were computed for our Z-up world, texel by texel, with that layout. So the program can read the sky with a world direction as it is.

### 4.2 The OpenGL commands you need

OpenGL keeps each texture on the GPU and gives you a number for it, its **name** (here `cubeMap`). You do not pass that number to every command. Instead you **bind** the texture once, and the next texture commands work on the bound texture. The first two lines are given in `init()`:

```CPP
glGenTextures(1, &cubeMap);                    // make one new texture; its name goes into cubeMap
glBindTexture(GL_TEXTURE_CUBE_MAP, cubeMap);   // the next commands work on it, as a cube map
```

Then come the two things you write in Task 1a: read an image file, and send it to one face.

**1. Read a PNG file: `readPNG()`** (in `Texture.h`, given).

```CPP
unsigned width, height;
std::vector<unsigned char> image = readPNG("Textures/sky_px.png", width, height);
```

`readPNG()` opens the file, fills `width` and `height` with the size of the image, and returns all its pixels as bytes: red, green, blue and alpha for the first pixel, then the next pixel, row by row. Our faces are 512 x 512, so `image` holds 512 x 512 x 4 = 1,048,576 bytes. If the file is missing, it prints an error and closes the program.

**2. Send an image to the GPU: `glTexImage2D()`** (OpenGL). This is the same command that sends the grass, rock and sand images in `loadTexture()` (`Texture.h`). It takes nine arguments. For a face of the cube map they are:

| # | Argument | What it means | What to pass |
|---|---|---|---|
| 1 | target | which image of the bound texture to fill | `GL_TEXTURE_CUBE_MAP_POSITIVE_X + i` (for a 2D texture: `GL_TEXTURE_2D`) |
| 2 | level | the mipmap level; 0 is the full size image | `0` |
| 3 | internal format | how the GPU stores the texels | `GL_RGBA8`: red, green, blue, alpha, 8 bits each |
| 4 | width | width of the image, in pixels | `width`, from `readPNG()` |
| 5 | height | height of the image, in pixels | `height`, from `readPNG()` |
| 6 | border | an old feature; it must be 0 | `0` |
| 7 | format | the order of the channels in your bytes | `GL_RGBA` |
| 8 | type | the type of each channel in your bytes | `GL_UNSIGNED_BYTE`: one byte each |
| 9 | data | where your bytes start in memory | `image.data()` |

So the only real difference from a 2D texture is the target. A 2D texture has one image, so its target is `GL_TEXTURE_2D`. A cube map has six, so the target says which face you are filling.

**3. The settings (given).** After the images, `init()` sets how the cube map is read: `GL_LINEAR` blends the four nearest texels of a face, so the sky looks smooth. `GL_CLAMP_TO_EDGE` is set for the three directions of a cube map, S, T and R, because a direction never leaves the cube. `GL_TEXTURE_CUBE_MAP_SEAMLESS` blends across the edges between two faces, so you do not see the seams of the cube.

| | 2D texture (`loadTexture()`) | Cube map (`Sky::init()`) |
|---|---|---|
| bind with | `GL_TEXTURE_2D` | `GL_TEXTURE_CUBE_MAP` |
| images | 1 | 6, all square and the same size |
| `glTexImage2D` target | `GL_TEXTURE_2D` | `GL_TEXTURE_CUBE_MAP_POSITIVE_X + i` |
| wrap directions | S and T | S, T and R |
| GLSL type | `sampler2D`, read with a `vec2` | `samplerCube`, read with a `vec3` |

### 4.3 TODO Task 1a: Upload the six faces

Open `Sky.h` and find `///TODO Task 1a`, about line 53. It sits right after the two given lines of Section 4.2.

Write a loop over the six faces, i = 0 to 5. In the loop:

1. declare `unsigned width, height;`
2. read the file of face i with `readPNG()`;
3. send it to face i with `glTexImage2D()`, with the nine arguments of the table in Section 4.2.

Here is the shape of the code. Fill in the two places marked `/* ... */`:

```CPP
for (int i = 0; i < 6; ++i) {
    unsigned width, height;
    std::vector<unsigned char> image = readPNG(/* the file of face i */, width, height);
    glTexImage2D(/* the target of face i */, 0, GL_RGBA8, width, height, 0,
                 GL_RGBA, GL_UNSIGNED_BYTE, image.data());
}
```

Do not flip or turn the images, and keep the order of `SKY_FACES`. If one face is missing, the cube map is **incomplete**, and OpenGL then reads black from every face. That is why the starter shows a black box.

Run the program. You should get Figure 5. The black box of Figure 2 now shows the sky. It is the cube of Figure 3a: 2 units wide, at the origin, in the middle of the island. The pictures are right, but the box is in the wrong place. Tasks 1b and 1c fix that.

![alt text](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/forest_sky_box.png "Figure 5: After Task 1a: the box has the sky on it, but it is a small box at the middle of the world.")

The haze and the reflections of Section 3.3 now work too. Look at the far side of the island.

If the box is still black, check that the loop runs six times and that the target is `GL_TEXTURE_CUBE_MAP_POSITIVE_X + i`, not `GL_TEXTURE_2D` or `GL_TEXTURE_CUBE_MAP`. If the sun is in the wrong place later, the faces are in the wrong order.

### 4.4 TODO Task 1b: A sky that moves with the camera

Open `Shaders/sky_vshader.glsl` and find `///TODO Task 1b`, about line 14.

The vertex shader passes the corner of the cube to the fragment shader as `dir`. The GPU interpolates it, so each pixel gets the direction from the middle of the cube through that pixel. The fragment shader reads the sky in that direction (it is given).

This is right only if **the camera is at the middle of the cube**. After Task 1a it is not: the cube sits at the origin, in the middle of the island (Figure 5), and the camera is somewhere else.

Why? Recall from the Viewing lecture that the view matrix does two things (Figure 6a):

```
V = | R  t |       R: 3 x 3 rotation, which way you look
    | 0  1 |       t: translation, where you are
```

The translation t moves the world so that the camera ends up at the origin. Applied to the sky cube, it moves the cube too, like any object. So the cube stays at its place in the world, and you can fly away from it (Figure 6b).

A real sky behaves differently. When you turn your head, the sky turns. When you walk 10 m, the sun stays in the same direction: the sky is too far away to come closer. So the sky must use the rotation R and **not** the translation t. In GLSL, `mat3(V)` keeps the top left 3 x 3 part of `V`, that is R. Then `mat4(...)` makes a 4 x 4 matrix of it again, with 0 in place of t:

```GLSL
mat4 Vsky = mat4(mat3(V));
```

Write this line instead of `mat4 Vsky = V;`. Now, wherever the camera is, the cube is drawn around it, and you are always in its middle (Figure 6c).

![alt text](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/forest_sky_view.png "Figure 6: (a) The view matrix V is a rotation R and a translation t; mat4(mat3(V)) keeps R and drops t. (b) With V, the sky cube stays at the origin, and from B it is a small box over there. (c) With mat4(mat3(V)), the cube is always around the camera.")

Run the program. You should get Figure 7. Now the cube is centered on the camera, and its directions are right. But the whole island is gone. The cube is only 1 to 1.7 units from the camera, so it is closer than almost everything else, and the depth test keeps the sky. Only a bit of the water, closer to the camera than the cube, is still in front of it. Task 1c fixes that.

![alt text](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/forest_sky_cover.png "Figure 7: After Task 1b: the sky is centered on the camera, but it covers everything farther than one unit.")

### 4.5 TODO Task 1c: Put the sky on the far plane

Find `///TODO Task 1c`, about line 20.

**The problem.** The depth test keeps, for each pixel, the surface nearest to the camera. After Task 1b the sky cube is centered on the camera, and it is small: each face is 1 unit from the camera at its middle, and about 1.7 units at a corner (the corner (1, 1, 1) is the square root of 3 away). The island and the sea are several units away. So for most pixels the sky cube is the nearest thing, and it hides the island behind it (Figure 8a). But the sky should always be the farthest thing: it should show only where nothing else is.

**The idea.** We do **not** make the cube bigger, and we do not move it. We only change the **depth** the GPU stores for each sky pixel: we make it 1, the depth of the far plane. The sky still covers the same pixels on the screen, but for the depth test it is now behind everything, like a painted backdrop at the far end of the scene.

**How the depth is computed.** It takes three steps:

1. The vertex shader multiplies the point by P and the view matrix. The result is `clip = (x, y, z, w)`. With our perspective matrix, w is the distance of the point in front of the camera.
2. The GPU divides by w. `x / w` and `y / w` say **which pixel** the point lands on. `z / w` is its **depth**: -1 for a point on the near plane, 1 for a point on the far plane, and in between for points in between.
3. For each pixel, the depth test keeps the surface with the smallest depth.

Here are the numbers of our program (near plane 0.01, far plane 50), for a point straight in front of the camera at distance d:

| Point | d | `clip.z` | `clip.w` | Depth `z / w` |
|---|---|---|---|---|
| on the near plane | 0.01 | -0.01 | 0.01 | -1 |
| middle of a sky face (Task 1b) | 1 | 0.980 | 1 | 0.980 |
| corner of the sky cube (Task 1b) | 1.73 | 1.711 | 1.73 | 0.989 |
| the island | 3 | 2.981 | 3 | 0.994 |
| on the far plane | 50 | 50 | 50 | 1 |

The sky's depth, 0.980 to 0.989, is smaller than the island's, 0.994. So the sky wins, and the island disappears.

**The fix.** Put w in place of z:

```GLSL
gl_Position = clip.xyww;
```

`clip.xyww` is the vector `(clip.x, clip.y, clip.w, clip.w)`. In step 2 the depth becomes `w / w = 1` for every sky point, whatever its distance. The middle of a face (z = 0.980, w = 1) now gets depth 1 / 1 = 1, and so does a corner (1.73 / 1.73 = 1). Because x, y and w are unchanged, `x / w` and `y / w` are unchanged too: the sky lands on exactly the same pixels as before. Only its depth changes. Now every surface of the scene, the island at 0.994 included, is nearer than the sky and wins the depth test, and the sky shows only where nothing else is (Figure 8b).

Making the cube really bigger would not work. A cube 1000 units wide lies beyond the far plane at 50, so the GPU clips it away, and there is no sky at all.

![alt text](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/forest_sky_depth.png "Figure 8: Side view of what the camera sees. (a) Before Task 1c, the sky cube is 1 to 1.7 units away: along a ray it is hit first, so it hides the island. (b) After clip.xyww, the sky has depth 1, on the far plane: the island is nearer and wins, and the sky shows where nothing else is.")

The depth buffer is cleared to 1, and the sky's depth is also 1. The usual depth test, `GL_LESS`, keeps a pixel only if it is **less** than what is there, and 1 is not less than 1, so the sky would never be drawn. So `Sky::draw()` sets `GL_LEQUAL` (less or equal) while it draws the sky. It is given. Also given: the sky is drawn after the terrain and the trees, so it only fills the pixels they left empty.

Run the program. You should get Figure 9: the island under an evening sky, with the sun in the upper left. The water reflects the sky, and the far sea melts into the sea of the sky.

![alt text](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/forest_step_1.png "Figure 9: After Task 1: the island under a real sky.")

If you still see the grey background, the faces were not uploaded, or `Vsky` still has its translation (Question 1). If the island is gone, check that you wrote `xyww`.

---

## 5. Task 2: A fly-through camera  (20%)

Until now the camera was fixed. Now you can fly. All of Task 2 is in `FlyCamera.h`.

**What the camera stores.** To build the view matrix, we need to know where the camera is and which way it looks. In the Viewing lecture, a camera is a position plus a rotation, and a rotation can be built from rotations about the x, y and z axes. Our fly camera uses two of them (Figure 10a):

* **yaw**: a rotation about the world's z axis. It turns you left or right, like shaking your head "no". Yaw = 0 looks along +x. It grows counterclockwise, seen from above.
* **pitch**: a rotation about the camera's side axis. It tilts you up or down, like nodding "yes". Pitch = 0 looks straight ahead, level with the ground. It is positive when you look up and negative when you look down.

There is no third rotation (roll, about the direction you look): a fly camera keeps the horizon level. So the camera stores three things: `position`, `yaw` and `pitch`, the angles in radians.

From the two angles, you compute two vectors in Task 2a: `front()`, the direction the camera looks, and `right()`, the direction to its right. `view()` is given. It is `lookAt(position, position + front(), up)`, the same `lookAt()` as in Recitations 7 and 8 (`Helpers/Matrices.h`): the camera stands at `position` and looks at the point one unit in front of it, with the world's z axis as up.

### 5.1 TODO Task 2a: The view direction and the right vector

Find `///TODO Task 2a`, about line 35. Write `front()`, the unit vector the camera looks along.

**Where the formula comes from.** Start with the camera looking along the x axis: the vector (1, 0, 0). Then apply the two rotations of the camera, as in the Viewing lecture:

1. **Pitch: rotate about the y axis.** With the right-hand rule, a positive rotation about y tilts the x axis **down**, toward -z. We want a positive pitch to look **up**, so we rotate by -pitch:

   ```
   Ry(θ) = |  cos θ   0   sin θ |          Ry(-pitch) (1, 0, 0) = ( cos(pitch), 0, sin(pitch) )
           |    0     1     0   |
           | -sin θ   0   cos θ |
   ```

   The vector now points up by the pitch angle. Its part along the ground has length `cos(pitch)`, and its height is `sin(pitch)` (Figure 10c).

2. **Yaw: rotate about the z axis.** This turns the vector around the vertical axis. The height stays the same, and the ground part turns by the yaw angle (Figure 10b):

   ```
   Rz(θ) = | cos θ  -sin θ   0 |          Rz(yaw) ( cos(pitch), 0, sin(pitch) )
           | sin θ   cos θ   0 |            = ( cos(pitch) cos(yaw),  cos(pitch) sin(yaw),  sin(pitch) )
           |   0       0     1 |
   ```

So, in our Z-up world:

```
front = Rz(yaw) Ry(-pitch) (1, 0, 0) = ( cos(pitch) cos(yaw),  cos(pitch) sin(yaw),  sin(pitch) )
```

![alt text](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/forest_camera_angles.png "Figure 10: (a) The camera: a position, the yaw (a rotation about z) and the pitch (a rotation about the camera's side axis); front() and right(). (b) Seen from above: the shadow of front() on the ground has length cos(pitch), and the yaw splits it into x and y. (c) Seen from the side: front() has length 1, a height sin(pitch) and a ground part cos(pitch).")

Check the formula with a few angles:

| yaw | pitch | front | You look |
|---|---|---|---|
| 0 | 0 | (1, 0, 0) | along +x |
| 90° | 0 | (0, 1, 0) | along +y |
| 0 | 90° | (0, 0, 1) | straight up |
| 0 | -30° | (0.87, 0, -0.5) | along +x, down at the ground |

The vector always has length 1: cos²(pitch) (cos²(yaw) + sin²(yaw)) + sin²(pitch) = cos²(pitch) + sin²(pitch) = 1. In C++, use `std::cos` and `std::sin`, and return a `Vec3`. The angles are already in radians.

Then write `right()`, about line 43. The right vector is horizontal and perpendicular to `front()` and to `up`. Seen from above, it is a quarter turn clockwise from where you look (Figure 10b). The cross product of two vectors is perpendicular to both, so the right vector is the cross product of `front()` and `up`. The order matters: check it with yaw = 0 and pitch = 0, where the camera looks along +x. In our world, with x forward and z up, the right is -y. `front().cross(up)` gives (1, 0, 0) x (0, 0, 1) = (0, -1, 0). That is right. `up.cross(front())` gives the left. Normalize the result: `front()` and `up` are not perpendicular when the camera looks up or down, so their cross product is shorter than 1.

### 5.2 TODO Task 2b: Moving with W, A, S and D

Find `///TODO Task 2b`, about line 50.

**The keyboard.** GLFW is the small library that opens our window and reads the keyboard and the mouse. One GLFW command is enough here:

```CPP
glfwGetKey(window, GLFW_KEY_W)     // GLFW_PRESS while W is held down, GLFW_RELEASE otherwise
```

The other keys are `GLFW_KEY_A`, `GLFW_KEY_S` and `GLFW_KEY_D`. `main.cpp` calls `move()` once per frame, so you only need to check each key and move a little if it is held. Holding a key then moves the camera a step every frame.

While a key is held, move the camera by `STEP` (Figure 11a):

* **W:** along `front()`. **S:** back, along `-front()`.
* **D:** along `right()`. **A:** back, along `-right()`.

Moving along a vector means adding it to the position: `position += STEP * front()` moves `STEP` units forward. Use four separate `if` statements, not `else if`, so that two keys can be held at once. W and D together fly forward and to the right.

![alt text](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/forest_camera_controls.png "Figure 11: (a) Task 2b: each key moves the position by STEP along front() or right(). (b) Task 2c: dragging the mouse to the right turns the camera right, and dragging it up makes it look up. (c) Task 2c: the pitch is kept between -89 and +89 degrees, because at 90 degrees front() is parallel to up and there is no right vector.")

The camera flies where it looks: W moves you up when you look up. It also flies through the ground and the trees. There is no collision.

The camera moves `STEP` = 0.015 units **per frame**. With 60 frames per second that is 0.9 units per second. On a computer that draws more frames per second, it flies faster. Assignment 2 fixes that: it scales the step by the time between two frames. Today we keep the fixed step.

### 5.3 TODO Task 2c: Looking around with the mouse

Find `///TODO Task 2c`, about line 58.

**The mouse (given).** `main.cpp` asks GLFW to call two of its functions. `mouseButtonCallback()` runs when a mouse button is pressed or released, and remembers whether the left button is down. `cursorPosCallback()` runs every time the mouse moves. It computes how far the mouse moved since the last time, `dx` pixels to the right and `dy` pixels down, and, while the left button is down, calls `camera.turn(dx, dy)`. You only write `turn()`.

Turn the camera the way the mouse moves (Figure 11b). On the screen, y grows **downward**.

* Mouse to the right (dx > 0): turn right. Turning right is clockwise seen from above, and the yaw is counted counterclockwise, so the yaw goes **down**: `yaw -= TURN * dx`.
* Mouse up (dy < 0): look up. The pitch goes up: `pitch -= TURN * dy`.

`TURN` is 0.004 radians per pixel: dragging the mouse 100 pixels turns the camera by 0.4 radians, about 23 degrees.

Then **clamp** the pitch to the range from `-PITCH_LIMIT` to `PITCH_LIMIT` (1.55 radians, about 89 degrees), with `std::max` and `std::min`:

```CPP
pitch = std::max(-PITCH_LIMIT, std::min(PITCH_LIMIT, pitch));
```

Why? At a pitch of 90 degrees you look straight up, and `front()` is parallel to `up` (Figure 11c). The cross product of two parallel vectors is zero, so `right()` and `lookAt()` have no right vector, and the picture breaks. Past 90 degrees the picture flips. The clamp keeps the camera just short of straight up and straight down.

Run the program. It starts with the same view as before (Figure 12). Now fly: drag to look around, and use W, A, S and D. Fly over the island, look back at the sun, and fly low over the water to see the sky in it.

![alt text](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/forest_step_2.png "Figure 12: After Task 2: the start view is the same as Figure 9, but now you can fly.")

If W flies backward, check the signs. If A and D are swapped, check the order in the cross product. If the mouse turns the wrong way, check the signs in `turn()`. If the view spins or disappears when you look up, check the clamp.

---

## 6. Task 3: L-system trees (advanced)  (30%)

An **L-system** grows a shape from a short string and a few rules. It has two parts: **rewriting**, which makes the string longer, and a **turtle**, which reads the string and draws it. Both are in `LSystem.h`.

The rest is given. `Forest.h` holds two kinds of tree, a broadleaf and a conifer, each with its own L-system:

```CPP
// broadleaf: axiom "FFX", rule X -> [&FX]/[&FX]/[&FX], 4 iterations, turn 32, roll 137.5 degrees
// conifer:   axiom "FA",  rules A -> F[&&&B]/[&&&B]/[&&&B]/[&&&B]/A  and  B -> F[-F][+F]B,  6 iterations
```

It grows each kind once with your code. `TreeMesh.h` turns the result into one mesh per kind: a cylinder for each branch and a small, rough ball of leaves for each leaf cluster. Then `Forest.h` plants about 280 trees at random spots on the island (on land, above the sea) and draws each kind with **instancing**: one call to `glDrawElementsInstanced` draws all the trees of one kind. Each copy reads its own spot, size and angle from a second buffer. So the mesh of a tree is on the GPU only once.

### 6.1 TODO Task 3a: Rewriting

Find `///TODO Task 3a`, about line 29. Start from the axiom. In each iteration, go through the string symbol by symbol. If the symbol has a rule, write the rule; otherwise copy the symbol. The result is the string for the next iteration.

For the broadleaf, one iteration turns `FFX` into

```
FF[&FX]/[&FX]/[&FX]
```

and two iterations into

```
FF[&F[&FX]/[&FX]/[&FX]]/[&F[&FX]/[&FX]/[&FX]]/[&F[&FX]/[&FX]/[&FX]]
```

All the symbols of one iteration are rewritten **at the same time**, from the old string. So build a new string, and do not change the old one while you read it.

`ls.rules` is a `std::map<char, std::string>`. `ls.rules.count(c)` is 1 if `c` has a rule, and `ls.rules.at(c)` is the rule.

Run the program. The console should now show `broadleaf: 643 symbols` and `conifer: 716 symbols`. There are still no trees: the turtle comes next.

### 6.2 TODO Task 3b: The 3D turtle

Find `///TODO Task 3b`, about line 65. The turtle is a **frame**: an affine transform `st.T`. Its origin is where the turtle is. Its local z axis is the direction it is heading. It starts at the foot of the tree, heading up. It also carries the length and the radius of the current branch.

| Symbol | What the turtle does |
|---|---|
| `F` | draw a branch, then move forward by `length` |
| `+`, `-` | turn by +`turn` or -`turn` degrees around its local x axis |
| `&`, `^` | pitch by +`turn` or -`turn` degrees around its local y axis |
| `/` | roll by `roll` degrees around its local z axis, the heading |
| `[` | push the state; the new branch is shorter and thinner |
| `]` | if a branch ends here, put a leaf cluster; then pop the state |
| other | nothing (`X`, `A` and `B` are only there to grow) |

**Local axes.** `Transform` is an Eigen affine transform. Multiplying on the **right** applies a change in the turtle's own frame:

```CPP
st.T = st.T * Eigen::AngleAxisf(a, Vec3::UnitX());       // turn around the turtle's own x axis
st.T = st.T * Eigen::Translation3f(0, 0, st.length);    // move forward, along the turtle's own z axis
```

So `&` always tilts the branch away from the branch it grows from, whichever way that one points. Question 5 shows what happens with the other order.

**A branch.** The cylinder of `TreeMesh.h` has radius 1 and goes from z = 0 to z = 1. Scaled by (radius, radius, length) and placed by the turtle, it becomes the branch:

```CPP
branches.push_back((st.T * Eigen::Scaling(st.radius, st.radius, st.length)).matrix());
```

Then move forward, and set `tip = true`: the turtle is at the end of a branch.

**The stack.** `[` saves the state with `stack.push_back(st)`, then makes the new branch shorter and thinner: `st.length *= ls.lengthDecay` and `st.radius *= ls.radiusDecay`. `]` brings the old state back with `st = stack.back()` and `stack.pop_back()`. Set `tip = false` in both.

**Leaves.** At `]`, if `tip` is true, the branch that just ended has nothing growing from it. Put a leaf cluster there, scaled by `ls.leafSize` in all three directions. After the loop, if `tip` is still true, put one more: the top of the tree.

Figure 13 shows the broadleaf after 1 to 4 iterations, seen from the side. Each X grows three new branches, so the number of branches about triples in each iteration.

![alt text](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/forest_growth.png "Figure 13: The broadleaf after 1, 2, 3 and 4 iterations, seen from the side.")

Run the program. The console should show

```
broadleaf: 643 symbols, 122 branches, 81 leaf clusters
conifer: 716 symbols, 187 branches, 120 leaf clusters
```

and you should get Figure 14: the island is covered with round broadleaf trees and pointed conifers. Each tree has its own size and angle, so they do not look like copies.

![alt text](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/forest_final.png "Figure 14: After Task 3: a forest of L-system trees.")

Now fly into the forest (Figure 15). Press **N** a few times for new forests. The trees grow anywhere on land, even on the rock and the snow. Assignment 2 fixes that with its texturing rules. Today any spot on land will do.

![alt text](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/forest_inside.png "Figure 15: Inside the forest, on the south slope of the island.")

Here is a short flight over the forest:

![alt text](https://github.com/jijup/GraphicsLab2026/blob/main/common/pics/forest_fly.gif "Figure 16: A flight over the forest, 4 seconds.")

Take two screenshots with **P**: one as the program starts, and one from inside the forest, after flying there. Rename them `forest.png` and `flying.png`. You need them for the submission.

---

## 7. Check yourself

- [ ] The `forest` project appears in your solution and builds with no errors.
- [ ] The console shows `Success` twelve times when the program starts.
- [ ] Your starter output matches Figure 2.
- [ ] After Task 1a, the box shows the sky (Figure 5).
- [ ] After Task 1, the island is under the evening sky, and the sea reflects it (Figure 9).
- [ ] After Task 2, W, A, S and D fly the camera, dragging turns it, and you cannot flip it over by looking up.
- [ ] After Task 3a, the console shows 643 and 716 symbols.
- [ ] After Task 3, the console shows the numbers of Section 6.2, and the island has a forest (Figure 14).
- [ ] You have saved `forest.png` and `flying.png`, answered the five questions in Section 8 and saved their screenshots.

---

## 8. Questions  (20%, 4% each)

Each question asks you to make **one small change**, run the program and look at the result. Then:

* take a screenshot with **P** and rename it to the file name given;
* answer the question in a few sentences in `answers.txt`.

**Start every question from your final code, and undo the change before the next one.** Remember to build again after every change.

**Question 1: A sky with a translation.** In `sky_vshader.glsl`, go back to `mat4 Vsky = V;` and keep `xyww`. Where is the sky now? Then fly away from the island and turn around (no screenshot for that). What happens to the sky as you fly? Why must the sky ignore the translation of the camera, and not its rotation?
*Hint:* a direction is a vector with w = 0. What does a translation do to it? *(save as `no_mat3.png`, at the start view)*

**Question 2: The opposite direction.** In `Shaders/sky_fshader.glsl`, add one minus sign: change `texture(sky, dir)` to `texture(sky, -dir)`. Run the program. What do you see where the sky was? Where did the sun go? Explain it with the idea that a cube map is read with a direction.
*Hint:* `-dir` points the other way. For a pixel above the horizon, `dir` points a little up. Where does `-dir` point? *(save as `opposite_sky.png`)*

**Question 3: Look up.** In `FlyCamera.h`, change `START_PITCH` from `-0.03f` to `0.5f`. Run the program. Where does the camera look now? Compute `front()` for both start pitches, with `START_YAW` = 2.34, and compare their z parts.
*Hint:* 0.5 radians is about 29 degrees. Which part of `front()` uses the pitch alone? *(save as `look_up.png`)*

**Question 4: More iterations.** In `Forest.h`, change the iterations of the broadleaf from 4 to 6. Write down the three numbers the console prints for the broadleaf. How fast does the string grow with the number of iterations, and why? How many leaf clusters would 10 iterations give, and what would that cost when drawing 150 trees?
*Hint:* how many X does one X make? Each leaf cluster is 20 triangles. *(save as `iterations_6.png`)*

**Question 5: World axes.** In `LSystem.h`, write the five rotations the other way round, on the left: `st.T = Eigen::AngleAxisf(...) * st.T;`. Keep the translation on the right. What happens to the trees? Explain the difference between `T * R` and `R * T`.
*Hint:* in `R * T`, R is applied after T. Around which point and which axes does it turn? *(save as `world_axes.png`)*

---

## 9. Submission

Submit through the **Recitation 9** assignment in MS Teams by **Monday 7 December, 11:59pm**.

Marks are based on attendance and a completed submission. The TA reviews a sample of submissions in detail. The weightings below show how the work is distributed and what the TA looks at.

| Part | Weight |
|---|---|
| Task 1: cube map skybox (Section 4) | 25% |
| Task 2: fly-through camera (Section 5) | 20% |
| Task 3: L-system trees (Section 6) | 30% |
| Questions, with their screenshots (Section 8) | 20% (4% each) |
| `forest.png` and `flying.png` | 5% |
| **Total** | **100%** |

Submit one zip file named `lastname_rec9.zip`, laid out like this:

```
lastname_rec9/
├── code/      your four files: Sky.h, FlyCamera.h, LSystem.h and Shaders/sky_vshader.glsl
└── output/    seven screenshots and your answers:
               forest.png         after Task 3, as the program starts
               flying.png         after Task 3, from inside the forest
               no_mat3.png        Question 1
               opposite_sky.png   Question 2
               look_up.png        Question 3
               iterations_6.png   Question 4
               world_axes.png     Question 5
               answers.txt        your answers to the five questions in Section 8
```

**Do not include the `build` folder.**

---

## 10. If something goes wrong

* **The `forest` project is not in the solution.** You have not rerun Configure and Generate since pulling. Go back to Section 2.
* **The console shows `Could not load Textures/sky_px.png`.** The program cannot find its textures. Build again, and run it from Visual Studio with `Ctrl+F5`.
* **The console shows `Failed:` and the program closes.** A shader did not compile. The message names the line, for example `ERROR: 0:14: ...` is line 14. The first block is the sky.
* **You changed a shader but nothing changed.** Build again before you run.
* **The sky is still black after Task 1a.** The loop did not run six times, or the target is `GL_TEXTURE_2D` or `GL_TEXTURE_CUBE_MAP` instead of `GL_TEXTURE_CUBE_MAP_POSITIVE_X + i`.
* **The sky is upside down, or the sun is in the wrong place.** The faces are in the wrong order. Use `SKY_FACES[i]` with `POSITIVE_X + i`, and do not flip the images.
* **A face is black, or the program stops with `GL_INVALID_VALUE`.** The width or the height is wrong. Pass the width and the height that `readPNG()` gives you.
* **The sky covers the island after Task 1c.** You wrote `clip.xyzw` or `clip.xyzz`. It is `xyww`.
* **The sky moves when you fly.** `Vsky` still has the translation (Question 1).
* **W flies backward, or A and D are swapped.** A sign in `move()`, or the order in the cross product in `right()`.
* **The camera turns the wrong way with the mouse.** A sign in `turn()`.
* **The camera does not move at all.** `move()` is still empty, or you used `GLFW_RELEASE`.
* **The view spins or disappears when you look up.** The pitch is not clamped.
* **The console shows 3 symbols after Task 3a.** The new string is not kept: `s = next` is missing, or it is inside the loop over the symbols.
* **The string is far too long, or the program hangs.** You change `s` while you read it, or you append the rule for every symbol.
* **There are branches but no leaves.** `tip` is never true at `]`: set it at `F`, and check it before you pop.
* **The trees are tall straight sticks.** The rotations do nothing: you forgot `st.T = ...`, or the angle is in degrees. Use `a` and `r`, which are in radians.
* **The trees are flat, like fans.** `&` and `^` use the same axis as `+` and `-`.
* **The program crashes at `]`.** The stack is empty: you pop without a push, or you push at `]` and pop at `[`.
* **The branches fly apart.** You multiply on the left (Question 5).
* **You cannot find your screenshots.** They are next to the program, in `build/forest/Release`.
* **The window does not open and the console mentions OpenGL 3.3.** The graphics driver is too old. Update it, or use a lab machine.

---

## Acknowledgements

The material in this recitation follows the lectures on textures, on viewing and on L-systems:

* OpenGL Textures (9.1): textures and texture units, used for the cube map in Task 1.
* Viewing (7.2): the view matrix and the perspective projection, used in Tasks 1 and 2.
* L-systems (10.2): rewriting and the turtle, used in Task 3.

References:

1. P. Prusinkiewicz and A. Lindenmayer. 1990. *The Algorithmic Beauty of Plants*. Springer-Verlag. Chapter 1.
2. N. Greene. 1986. Environment mapping and other applications of world projections. *IEEE Computer Graphics and Applications* 6, 11, 21 to 29.
3. C. Schlick. 1994. An inexpensive BRDF model for physically-based rendering. *Computer Graphics Forum* 13, 3, 233 to 246.
4. S. Marschner and P. Shirley. 2021. *Fundamentals of Computer Graphics* (5th ed.). CRC Press. Chapters on viewing and texture mapping.

The exercise is adapted from the mesh and skybox recitation of the previous offering of this course: the sky cube, the cube map shaders and the yaw and pitch camera come from there. The sky, the textures and the trees were generated procedurally for this recitation. LLMs were used to help write additional code, the illustrative figures and the text of this recitation. All content was reviewed, edited and tested by the course instructor.
