# Closure of Meshes

This is a transcription of my blackboard notes.

## Definition

A mesh $M$ consists of a set of splines $\lbrace S_1, \cdots, S_2\rbrace$ and a set of properties $P$.

Splines are defined as any path through space: $`S:\mathbb{R}^{+}\supseteq\mathscr{D}(S)\ni t\mapsto S(t) \in \mathbb{R}^3`$

$\mathscr{D}$ is the definition set of a spline, but while the arc length (i.e., the path integral) between two parameter values $t, t+\Delta t$ in $`\mathscr{D}(S_1)`$ and $`\mathscr{D}(S_2)`$ should be the same by means of implementation, these parameters themselves are not correlated to each other.

The arc length (path integral) between two parameter values $t$ and $t+\Delta t$ for a spline $S$ is given by:

$$
L_{[t, t+\Delta t]} = \int_{t}^{t+\Delta t} \left\| \frac{dS}{dt}(\tau) \right\| d\tau
$$

For implementation, this arc length should be uniform for corresponding intervals on $S_1$ and $S_2$, even though the parameterizations $t$ and $t'$ themselves are not directly correlated.

Splines $S_1$ and $S_2$ are adjacent to each other if marked as adjacent. This is an explicit marking and requires the perpendicularity of the splines, which is made sure. The set of adjacent splines for $S_1$ is $`\mathcal{A}(S_1)`$.

## Closure

We only look at a section. If there is something about the mesh that is not closed, but individually they are closed, then the mesh just consists of two meshes.

**Perpentidularity**: $`S_1 \perp S_2`$ iff $`\exists t \in \mathscr{D}(S_1) \wedge \exists t' \in \mathscr{D}(S_2) : S_1(t) = S_2(t')`$.

**Closure**: A mesh is closed iff $\forall S \in M : \exists S' \in M : S \perp S'$.

This notion of closure is very loose and not really a classical notion of closure, but the important part is that the connection of two splines (through being adjacent) is sufficient to produce triangles.

**Extrusion**: If $S \in M$ is being extruded using a base shape $G$, then $S$ can be closed using $G$, by connecting copies of $G$ that are being placed along the spline. This is the geometrization version that produces plant meshes in [CPlantBox](https://github.com/Plant-Root-Soil-Interactions-Modelling/CPlantBox/pull/101) currently.

**Ring Closure**: if $S \in M$ is a ring, then it is closed by definition. This leads to undefined behavior, but visual feedback is given to the user. A ring is closed to a mesh by connecting a linspace between the first and last point of the ring. We are using `kMeans` to identify good center points for triangulization, until we find a better solution. "Ring" here means that the spline is connected with itself and does not refer to a geometric shape.

## Geometrization

1) Identify subset of primary splines $`S_P`$: $`\min \left\vert S_P\right\vert`$ such that $`\mathcal{A}(S_P) = M`$. The adjacent splines must cover the whole space.
2) Split $`S \in M \setminus S_P`$ such that each end is now connected to a primary spline. This is mostly for simplicity when triangulating.
3) Interpolate splines, yielding a map $`\mathcal{C}_{S^\ast}: S^\ast \in \left(M \setminus S_P\right), t \in \mathcal{D}(S_P) \mapsto S_t`$. With a new spline $S_t$ at each point.
4) Using the splines $S_t$ and $S_{t + \Delta t}$, use the `fillbetween` function to triangulate.

### fillBetween function

The fill between function follows the following steps:

1) Allocate points by sampling the spline in the $`\left[0,T\right]`$ interal.
2) Allocate normals and tangents by sampling spline derivatives.
3) UV coords are dependent on the adjunct map (pending implementation)
4) Finally, triangles are evaluated by progressing through the points. If A has more points than B, then a random subset of B will be used for wedges.

## Example of a usual closure

<img src="https://github.com/user-attachments/assets/fe4c4940-25d5-4044-a993-ffb879b6cd7e" alt="usual closure" width="400px" style="display: block; margin: auto;background: white;">

A) Consider a spherical mesh that is defined through a set of splines.

B) These splines (in this example) are quadratic Bezier splines.

C) The "closure" in this case uses the fillbetween function to connect splines, where the spline shown in grey is interpolated towards the next spline along our primary spline.
