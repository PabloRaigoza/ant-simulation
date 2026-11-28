# Ant Simulation

A Unity-based simulation of ant colony behavior, decentralized decision-making, pheromone-based communication, and collective foraging on dynamically changing terrain. The simulation uses parallel processing and GPU instancing to manage multiple interacting agents efficiently.

[Demo Videos](https://www.youtube.com/playlist?list=PLu9kUkKTgYn74Nu8cCHQm_KtvOP0BTpmp)

## Features

- Procedural, dynamic terrain using Perlin noise
- Ant movement on irregular terrain
- Scalable agent simulation using Unity Jobs and Burst
- Dual pheromone trails and probabilistic navigation
- Emergent path formation through collective behavior
- Procedural food generation and consumption

## Dynamic Terrain Maps with Perlin Noise

![Torus and sphere with Perlin noise](images/terrain.png)

The `TerrainGenerator` constructs toroidal and spherical meshes using radial coordinates. Radius and latitude/longitude vertex counts control the size, shape, and resolution of the terrain. Vertices are organized into triangles, and normals are computed for rendering.

### Mesh Geometry

Torus (equation reproduced as written in the report):

$$
\begin{aligned}
x(\theta,\phi)&=(R+r\cos\theta)\cos\theta \\
y(\theta,\phi)&=(R+r\cos\theta)\sin\theta \\
z(\theta,\phi)&=r\sin\theta
\end{aligned}
$$

Sphere:

$$
\begin{aligned}
x(\theta,\phi)&=r\sin\theta\cos\phi \\
y(\theta,\phi)&=r\sin\theta\sin\phi \\
z(\theta,\phi)&=r\cos\theta
\end{aligned}
$$

### Layered Perlin Noise

Vertex heights are adjusted using multiple octaves of Perlin noise to create fractal-like surface features:

$$
N(v_i)=\sum_{o=0}^{O-1}A_o\cdot P(F_o,v_i)
$$

where $v_i$ is the vertex position, $O$ is the number of octaves, and $P$ is the Perlin noise function. Amplitude and frequency at octave $o$ are controlled by persistence and lacunarity:

$$
A_o=A_{\mathrm{init}}(K_{\mathrm{persistence}})^o
$$

$$
F_o=F_{\mathrm{init}}(K_{\mathrm{lacunarity}})^o
$$

To obtain a more isotropic noise field, six two-dimensional Perlin noise samples are averaged across plane projections:

$$
P(x,y,z)=\frac{1}{6}\left[P_2(x,y)+P_2(y,z)+P_2(x,z)+P_2(y,x)+P_2(z,y)+P_2(z,x)\right]
$$

Vertex positions are recalculated at each update, shifting the noise sampling region linearly with time to create rolling hills and shifting dunes.

## Ant Movement on Irregular Terrain

Ant movement uses raycasting, state-driven behavior, and pheromone-based navigation to respond to food, nests, and pheromone trails.

1. Represent each ant's position using an abstract sphere with a defined radius.
2. Identify candidate mesh triangles whose bounding boxes intersect the sphere.
3. Cast a ray from the ant in the negative direction of the mesh normal.
4. Register intersections within the triangle and the sphere's radius.
5. Select the nearest contact point.
6. Project movement directions onto the plane of the nearest triangle.

![Projection of movement onto the terrain plane](images/movement.png)

## Ant Scalability and Optimization

| Technique                     | Implementation                                               |
| ----------------------------- | ------------------------------------------------------------ |
| Unity Jobs and Burst Compiler | Distributes movement and pheromone deposition across CPU cores and compiles jobs into optimized native code. |
| NativeArrays                  | Stores positions, rotations, states, and pheromones in contiguous memory using persistent allocators to reduce fragmentation and garbage collection pauses. |
| GPU instancing                | Renders multiple ant meshes in a single draw call and updates colors and transforms on the GPU. |
| NativeQueues                  | Uses parallel writers for thread-safe, concurrent pheromone deposition. |

## Pheromone Trails

Each ant operates in one of two states:

| State  | Objective              | Follows         | Deposits        |
| ------ | ---------------------- | --------------- | --------------- |
| Search | Locate food            | Food pheromones | Home pheromones |
| Return | Bring food to the nest | Home pheromones | Food pheromones |

Ants switch to Return when they find food and back to Search when they reach the nest. Food and nest detection use a distance threshold.

### Probabilistic Navigation

Ants perform random walks while checking for targets and pheromones on neighboring vertices. When pheromones are detected, an ant selects one of three vertices using weighted random sampling based on pheromone concentration. An additional multiplier favors the vertex with the highest concentration, encouraging gradient following while preserving some exploration.

### Pheromone Deposition and Decay

- Deposition begins when an ant changes state.
- The amount deposited progressively decreases, creating a directional gradient.
- Existing pheromones decay exponentially over time.

![Search and Return mode pheromone trails](images/pheromones.png)

*Left: Search mode, depositing home pheromones. Right: Return mode, depositing food pheromones.*

## Social Behavior and Path Formation

Shorter paths emerge from local interactions without centralized coordination. Random deviations allow ants to explore alternatives to established trails. Shorter routes retain relatively stronger pheromone signals due to decay, attracting more ants and reinforcing those routes. Over time, this feedback can shorten an initially zigzagging trail between a food source and the nest.

## Food Generation and Interaction

![Food objects and ants near the nest](images/food.png)

Food sources are represented by hamburgers spawned at randomly selected mesh vertices. Each hamburger is oriented with its top facing away from the center of the terrain object.

- When an ant occupies the same tile as a food source, the food object shrinks to represent consumption.
- The ant switches to Return mode and heads toward the nest.
- The number of food sources is configurable through the Ant-Colony interface in the UI.
- Food objects remain attached to the dynamic terrain by updating their global positions whenever their associated mesh vertices move.

## Contributors

- Pablo Raigoza
- Bodong Liu
- Shao Stassen
- Yi Kai Ong
