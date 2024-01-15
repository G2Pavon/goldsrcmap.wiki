# Class `Brush`

Represents a brush defined by a list of faces. A brush is a convex polyhedron defined by the intersection of half-spaces.

## Attributes

- `id` (int): The unique identifier for the brush.
- `faces` (list[Face]): The faces that compose the brush.
- `face_counter` (int): Counter for assigning unique IDs to faces.
- `_vertices` (list[Point]): Cached list of vertices for the brush.
- `_origin` (Optional[Point]): Cached centroid of the brush.

## Methods

##### `__init__`_(self)_

> Constructor method for the `Brush` class.

```Python
b = Brush()
```

---

##### `vertices`_(self)_

> Get a list of vertices of the brush.

```Python
brush_verts = b.vertices
```

---

##### `origin`_(self)_

> Get the origin (centroid) of the brush.

```Python
brush_centroid = b.origin
```

---

##### `edges`_(self)_

> Get a list of edges of the brush.

```Python
brush_edges = b.edges
```

---

##### `add_face`_(self, *args: Union[Face, list[Face]])_

> Add face(es) to the brush.

```Python
# Add faces individually
b.add_face(face1)
b.add_face(face2)
```

```Python
# Add all faces at once
b.add_face(face1, face2)
```

---

##### `bounding_box_origin`_(self)_

> Return the origin of the bounding box enclosing the brush.

```Python
bbox_center = b.bounding_box_origin()
```

---

##### `centroid`_(self)_

> Return the origin (centroid) of the brush.

---

##### `copy`_(self)_

> Create a deep copy of the brush.

---

##### `has_texture`_(self, name: str, exact: bool = True)_

> Check if any brush face has a specific texture.

---

##### `move_by`_(self, x: float, y: float, z: float)_

> Move the brush by specified offsets.

---

##### `move_to`_(self, x: float, y: float, z: float, centroid=True, bbox=False)_

> Move the brush to a specific coordinate.

---

##### `replace_texture`_(self, old: str, new: str)_

> Replace a texture on faces that have the specified texture.

---

##### `rotate_x`_(self, angle: float, center: Point = Point(0,0,0))_

> Rotate the brush around the X-axis.

---

##### `rotate_y`_(self, angle: float, center: Point = Point(0,0,0))_

> Rotate the brush around the Y-axis.

---

##### `rotate_z`_(self, angle: float, center: Point = Point(0,0,0))_

> Rotate the brush around the Z-axis.

---

##### `rotate_xyz`_(self, phi, theta, psi)_

> Rotate the brush around the XYZ axes.

---

##### `rotate_around_axis`_(self, angle: float, axis: Vector3)_

> Rotate the brush around a specified axis.

---

##### `set_texture`_(self, new_texture: str)_

> Set a new texture for all faces in the brush.

---

##### `_get_vertices`_(self)_

> Return the vertices of the brush.

---

##### `support`_(self, direction: Vector3)_

> Find the point on the brush farthest in the given direction.

---

##### `__repr__`_(self)_

> Return a string representation of the brush.

---

##### `__iter__`_(self)_

> Return an iterator over the faces of the brush.
